# EC2 + Custom VPC Project — AWS Networking

![VPC Architecture](vpc-architecture-diagram.svg)

## Description
Deployed an EC2 instance running nginx, then built a custom VPC from scratch (VPC, public subnet, Internet Gateway, route table) to understand and demonstrate core AWS networking. Includes real troubleshooting: diagnosing an SSH connectivity issue and catching/fixing a misconfigured route table.

## What I Built
## Live Server Proof
![Live nginx server](01-live-nginx-server.png)

## Route Table Configuration
![Route table confirmed](02-route-table-confirmed.png)

## VPC Resource Map
![VPC resource map](03-vpc-resource-map.png)
- Launched a t3.micro EC2 instance running Amazon Linux, installed and configured nginx
- Diagnosed an EC2 Instance Connect SSH failure caused by AWS's service IP ranges, not a simple security group misconfiguration
- Built a custom VPC (`10.0.0.0/16`) with a public subnet (`10.0.1.0/24`)
- Created and attached an Internet Gateway
- Configured a route table with a `0.0.0.0/0 → Internet Gateway` rule and associated it with the subnet
- Caught and corrected a real mistake: initially edited the wrong VPC's route table, identified the error by checking the CIDR range, and fixed it properly

## What Makes a Subnet "Public"
A subnet is public only when three things are true together: the VPC has an Internet Gateway attached, the route table has a rule sending internet traffic to that gateway, and the subnet is associated with that route table. Removing any one of these makes it private again.

## Next Steps
- Launch a fresh EC2 instance directly inside this custom VPC's public subnet to prove connectivity end-to-end
- Add a private subnet for a future database tier
- Explore adding a NAT Gateway to allow outbound-only internet access from a private subnet
