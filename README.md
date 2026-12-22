# vpc

AWS CloudFormation template for an Amazon VPC. Used by ON-AWS deployments.

It creates a VPC over 3 Availability Zones with:

- 3 public subnets (one shared route table to the internet gateway)
- 3 private subnets (one route table per AZ)
- outbound internet for the private subnets through a NAT in each AZ:
  a Spot NAT instance (default) or a managed NAT Gateway
- free S3 and DynamoDB gateway endpoints on the private route tables
- VPC flow logs to CloudWatch Logs
- optional IPv6 with an egress-only internet gateway for the private subnets

```
                 Internet
                    |
              Internet gateway
                    |
   +----------------+----------------+
   | PublicSubnetA  PublicSubnetB  PublicSubnetC
   |   NAT A          NAT B          NAT C
   |    |              |              |
   | PrivateSubnetA PrivateSubnetB PrivateSubnetC
   +---------------------------------+
           S3 / DynamoDB gateway endpoints
```

## Deploy

```bash
aws cloudformation deploy \
  --stack-name vpc \
  --template-file template.yaml \
  --capabilities CAPABILITY_IAM CAPABILITY_AUTO_EXPAND
```

`CAPABILITY_AUTO_EXPAND` is needed for the `AWS::LanguageExtensions` transform.

## Parameters

| Name | Default | Notes |
|---|---|---|
| `VpcCidr` | `10.192.0.0/17` | Six subnets are carved from it: public A, B, C, then private A, B, C |
| `SubnetCidrBits` | `12` | Host bits per subnet. `12` = /20 |
| `EnableIpv6` | `false` | Amazon-provided /56. Private subnets use an egress-only gateway |
| `UseNatGateway` | `false` | `true` = managed NAT Gateway per AZ |
| `NatInstanceBpaExclusion` | `true` | NAT instances only. See VPC Block Public Access below |
| `ImageId` | latest AL2023 arm64 | NAT instance AMI (Graviton only) |
| `LogRetentionInDays` | `30` | Flow log retention |
| `LogKmsKeyArn` | empty | Optional KMS key for flow logs |

With the defaults the subnets are the same as in earlier versions of this
template, so an update does not replace them.

## Outputs

All outputs are exported as `<stack name>-<output name>`.

| Output | Value |
|---|---|
| `VPC` | VPC ID |
| `VpcCidr` | VPC IPv4 CIDR |
| `PublicSubnets` | Comma-separated subnet IDs |
| `PrivateSubnets` | Comma-separated subnet IDs |
| `PrivateRouteTables` | Comma-separated route table IDs |
| `NatSecurityGroup` | NAT instance security group (NAT instances only) |

Example: `!Split [',', !ImportValue vpc-PrivateSubnets]`.

## NAT choice and cost

| | NAT instance (default) | NAT Gateway |
|---|---|---|
| Cost | Spot `t4g.nano` (fallback `t4g.micro`), a few USD per month per AZ | About 32 USD per month per AZ plus data processing |
| Ports | TCP 80 and 443 only | All |
| Failover | Another AZ's NAT takes over within a minute | Managed |
| Bandwidth | Burstable, small | Up to 100 Gbps |

Use NAT instances for dev and test. Use `UseNatGateway=true` for production.

### How NAT instances work

- Each AZ has an EC2 Fleet that keeps one Graviton (arm64) Spot instance
  running: `t4g.nano` first, `t4g.micro` when nano capacity is short.
- On boot, `cfn-init` turns on IP forwarding and masquerading, turns off the
  source/destination check, and installs `/usr/local/bin/nat-routes.sh`.
- A systemd timer runs `nat-routes.sh` every minute. Each NAT owns the default
  route of its own AZ. It also takes over another AZ's route while that route is
  missing or a blackhole, for example after a Spot interruption. When the
  other AZ's NAT comes back, it takes its route back.
- The NAT security group allows only TCP 80 and 443 from the private subnets.
  Add rules to `NatSecurityGroup` for other outbound ports.
- A 1 GiB swap file is added because `nano` instances have 0.5 GiB of memory
  and `dnf` (from `cfn-init` or SSM Patch Manager) can run out of memory.

### VPC Block Public Access

When the account or Region has VPC Block Public Access in `block-ingress` or
`block-bidirectional` mode, internet replies to instances with public IPs are
dropped. NAT Gateways are exempt, NAT instances are not. With
`NatInstanceBpaExclusion=true` the template adds an `allow-bidirectional`
exclusion for each public subnet. Security groups still filter inbound traffic.
`allow-egress` does not work in `block-ingress` mode.

Set it to `false` when your organization does not allow exclusions, and use
`UseNatGateway=true` instead.

## Checks

CI runs `cfn-lint` and `cfn-guard` (rules in `guard/`) on every push and pull
request. To run them locally:

```bash
pip install cfn-lint
cfn-lint template.yaml
cfn-guard validate --data template.yaml --rules guard/
```
