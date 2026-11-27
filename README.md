# Secure Private EC2 Internet Connectivity Using AWS NAT Gateway

Give a private EC2 instance safe, outbound-only internet access through a NAT Gateway, with no public IP on the instance and no unsolicited inbound traffic from the internet.

**Tech stack:** AWS VPC, Subnets (public and private), Internet Gateway, NAT Gateway, Elastic IP, Route Tables, Security Groups, EC2 (Amazon Linux 2023), SSH bastion access. Region: us-east-1 (N. Virginia).

---

## Purpose and use cases

### The problem
Backend servers often need the internet for routine, outbound reasons: operating-system security updates, package installs, pulling container images, and calling approved external APIs. At the same time, those servers should not be reachable from the public internet. Giving them a public IP to let them "reach out" also exposes them to inbound attacks, which is exactly what you do not want for a server that holds business logic or sensitive data.

### The solution
Place the backend EC2 instance in a private subnet with no public IP, and route its internet-bound traffic (`0.0.0.0/0`) to a NAT Gateway that lives in a public subnet. The NAT Gateway performs source network address translation and forwards the traffic out through the Internet Gateway using its Elastic IP. Because NAT is stateful and connection-initiation only flows outbound, the private instance can start connections to the internet, but hosts on the internet cannot start connections to it.

### Real-world use cases
- **E-commerce:** private application and database servers that must fetch updates or reach a payment provider, without being internet-facing.
- **Banking and financial services:** application servers in private subnets that pull approved patches and talk to external services through a single, controlled egress IP.
- **Healthcare:** internal systems that reach licensed external services and software repositories while staying privately addressed.
- **Software teams:** build and application servers that install packages, pull Docker images, and retrieve dependencies during deployment, with no public exposure.

### What this project demonstrates
- Designing a VPC with separated public and private subnets.
- Correct route-table design for public (IGW) and private (NAT) egress.
- Deploying a public NAT Gateway with an Elastic IP.
- Using a public EC2 instance as a bastion (jump) host to administer a private instance over its private IP.
- Proving the control works: the private instance has no internet before the NAT route exists, and gains outbound internet after it.

---

## Architecture

![NAT Gateway architecture diagram](assets/nat-gateway-architecture.png)

**Deployed values**

| Resource | Value |
|---|---|
| VPC | `my-project-2-vpc`, CIDR `10.0.0.0/24` |
| Public subnet | `proj-2-public-subnet`, `10.0.0.0/25`, AZ `us-east-1a` |
| Private subnet | `project-2-private-subnet`, `10.0.0.128/26`, AZ `us-east-1a` |
| Internet Gateway | `project-2-IGW` |
| NAT Gateway | `project-2-NAT-gateway` (Public) with an Elastic IP, private `10.0.0.112` |
| Public EC2 (bastion) | `project-2-public-ec2`, private `10.0.0.126`, public IP assigned |
| Private EC2 | `project-2-private-ec2`, private `10.0.0.163`, no public IP |

**Traffic flows**
1. **Public access:** Public EC2 reaches the internet through the Internet Gateway using its public IP (public route table `0.0.0.0/0` to IGW).
2. **Administration:** From the public EC2 (bastion), SSH into the private EC2 using its private IP `10.0.0.163` over the VPC local route (`10.0.0.0/24` local). The private instance is never exposed to the internet.
3. **Private egress:** Private EC2 sends internet-bound traffic to the NAT Gateway (private route table `0.0.0.0/0` to NAT). The NAT Gateway translates the source address and forwards it through the Internet Gateway. Return traffic flows back along the same path.

---

## Build walkthrough

Sensitive identifiers (AWS account ID and public IP addresses) are redacted with solid bars. Resource IDs are left visible on purpose, as evidence of the real deployment.

### 1. Create the VPC
`my-project-2-vpc` with CIDR `10.0.0.0/24`.
![VPC](screenshots/01-vpc.png)

### 2. Create the public subnet
`proj-2-public-subnet`, `10.0.0.0/25`, in `us-east-1a`.
![Public subnet](screenshots/02-public-subnet.png)

### 3. Create the private subnet
`project-2-private-subnet`, `10.0.0.128/26`, in `us-east-1a`.
![Private subnet](screenshots/03-private-subnet.png)

### 4. Create and attach the Internet Gateway
`project-2-IGW`, attached to the VPC.
![Internet Gateway](screenshots/04-internet-gateway.png)

### 5. Public route table
Associated with the public subnet, default route `0.0.0.0/0` to the Internet Gateway.
![Public route table](screenshots/05-public-route-table.png)

### 6. Private route table
Associated with the private subnet, default route `0.0.0.0/0` to the NAT Gateway.
![Private route table](screenshots/06-private-route-table.png)

### 7. Public EC2 instance (bastion)
`project-2-public-ec2`, running, with a public IPv4 address and private IP `10.0.0.126`.
![Public EC2 instance](screenshots/07-public-ec2-instance.png)

### 8. Private EC2 instance
`project-2-private-ec2`, running, private IP `10.0.0.163`, with no public IPv4 address.
![Private EC2 instance](screenshots/08-private-ec2-instance.png)

### 9. NAT Gateway
`project-2-NAT-gateway`, connectivity type Public, state Available, in the public subnet.
![NAT Gateway](screenshots/09-nat-gateway.png)

### 10. Elastic IP
A public Elastic IP allocated and associated with the NAT Gateway.
![Elastic IP](screenshots/10-elastic-ip.png)

### 11. Public EC2 internet and bastion test
From the public EC2, ping to `8.8.8.8` succeeds (internet reachable), and SSH from the public instance into the private instance over private IP `10.0.0.163` succeeds, confirming the bastion path.
![Public EC2 internet and bastion test](screenshots/11-public-ec2-internet-test.png)

### 12. Private EC2 before the NAT route
From the private EC2, ping to `8.8.8.8` returns 100 percent packet loss. With no `0.0.0.0/0` route to the NAT Gateway yet, the private instance has no internet path.
![Private EC2 before NAT](screenshots/12-private-ec2-before-nat.png)

### 13. Private EC2 after the NAT route
After adding `0.0.0.0/0` to the NAT Gateway in the private route table, ping to `8.8.8.8` succeeds with 0 percent loss. The private instance now has outbound internet through the NAT Gateway, still with no public IP.
![Private EC2 after NAT](screenshots/13-private-ec2-after-nat.png)

---

## Validation and testing

| Test | Expected result | Observed |
|---|---|---|
| Public EC2 internet access | Successful | Ping to `8.8.8.8` succeeds |
| Bastion SSH to private EC2 | Successful over private IP | SSH from `10.0.0.126` to `10.0.0.163` succeeds |
| Private EC2 before NAT route | No internet access | 100 percent packet loss |
| Private EC2 after NAT route | Outbound internet works | 0 percent packet loss |
| Private EC2 public IP | None assigned | Public IPv4 address is empty |
| Private EC2 inbound from internet | Not permitted | No public IP and no inbound path |

The before-and-after ping tests are the key evidence: the only change between failure and success is the private route table pointing `0.0.0.0/0` at the NAT Gateway.

---

## Security considerations

- **No public IP on the private instance.** The backend server is never directly addressable from the internet.
- **Outbound-only by design.** NAT is stateful: the private instance can start outbound connections, but the internet cannot start inbound connections to it.
- **Bastion access, not direct exposure.** Administration of the private instance goes through the public EC2 bastion over the VPC private network, so SSH to the private instance is never opened to `0.0.0.0/0`.
- **Security groups still apply.** A NAT Gateway does not replace security groups or network ACLs. The private instance's security group should allow SSH only from the bastion's security group, and outbound only as needed.
- **Single controlled egress IP.** All private egress leaves through the NAT Gateway's Elastic IP, which external services can allow-list.
- **Redaction.** AWS account ID and public IP addresses are redacted in all screenshots. Resource IDs are retained as evidence; the lab environment values are no longer live.

---

## Cost note

A NAT Gateway bills per hour plus a per-GB data-processing charge, and the Elastic IP incurs cost while allocated. These charges apply whether or not traffic flows, so lab resources should be deleted after use. For production resilience, AWS recommends one NAT Gateway per active Availability Zone; for some AWS-service traffic, VPC endpoints can be cheaper and keep traffic off the NAT Gateway entirely. This project uses a single NAT Gateway in one AZ to keep the lab focused and low-cost.

---

## Skills demonstrated

- AWS VPC design: CIDR planning, public and private subnet separation.
- Routing: public route table to Internet Gateway, private route table to NAT Gateway.
- NAT Gateway and Elastic IP provisioning for controlled outbound connectivity.
- EC2 provisioning with and without public IPs, bastion-host access pattern.
- Network isolation and least-exposure design.
- Hands-on validation of a networking control with reproducible before-and-after tests.

---

## Repository structure

```
aws-nat-gateway-private-ec2/
├── README.md
├── assets/
│   └── nat-gateway-architecture.png      # architecture diagram (draw.io, AWS icons)
└── screenshots/
    ├── 01-vpc.png
    ├── 02-public-subnet.png
    ├── 03-private-subnet.png
    ├── 04-internet-gateway.png
    ├── 05-public-route-table.png
    ├── 06-private-route-table.png
    ├── 07-public-ec2-instance.png
    ├── 08-private-ec2-instance.png
    ├── 09-nat-gateway.png
    ├── 10-elastic-ip.png
    ├── 11-public-ec2-internet-test.png
    ├── 12-private-ec2-before-nat.png
    └── 13-private-ec2-after-nat.png
```
