# AWS VPC Networking Explained: Public vs. Private Subnets, Internet Gateway, NAT, Bastion Hosts, and VPC Endpoints

> **Audience:** Beginner to advanced cloud, DevOps, platform, and SRE engineers  
> **Scope:** IPv4-focused VPC networking, outbound connectivity, and administrative access  
> **Lab context:** A VPC using `10.1.0.0/16`, with a private subnet `10.1.1.0/24` and a public subnet `10.1.2.0/24`. These are illustrative lab CIDRs, not universal defaults.

## 1. Start with the problem, not the AWS console

Imagine a company running an application on Amazon Web Services (AWS).

The application has a web tier, an application tier, and a database tier. Users must reach the website, but the database should not be directly reachable from the public internet. Application servers may need to download operating-system updates, call third-party APIs, or upload files to Amazon Simple Storage Service (S3), even though they should not have public IP addresses.

This creates three different networking requirements:

1. **Inbound access:** How can legitimate users reach the public application?
2. **Administrative access:** How can engineers securely manage private servers?
3. **Outbound access:** How can private servers initiate connections to external destinations without becoming directly internet-reachable?

These are different problems. AWS provides different building blocks for them. Confusing a bastion host with a Network Address Translation (NAT) device is a common design mistake because both may be EC2 instances placed in public subnets, but their responsibilities are different.

This article builds a mental model for the components before showing how they fit together.

## 2. The basic network model

A Virtual Private Cloud (VPC) is a logically isolated virtual network in an AWS Region. You choose one or more IP address ranges for it. Subnets divide that address space into smaller network segments, and each subnet exists in one Availability Zone (AZ).

For the running example:

| Network | CIDR | Purpose |
|---|---|---|
| VPC | `10.1.0.0/16` | Overall private address space |
| Public subnet | `10.1.2.0/24` | Internet-facing infrastructure such as a load balancer or NAT device |
| Private subnet | `10.1.1.0/24` | Application or backend workloads |

A `/16` contains a larger address range than a `/24`. The subnet ranges must be valid, non-overlapping subsets of the VPC range.

### 2.1 What is a subnet?

A subnet is a range of IP addresses within a VPC, placed in one AZ. It is a network placement boundary, not a security policy by itself.

A subnet does not become public because its name contains the word `public`, because it has a public IP setting enabled, or because a security group allows inbound traffic.

### 2.2 What makes a subnet public or private?

The subnet's associated route table determines whether it has a direct route to an Internet Gateway (IGW).

- A **public subnet** has a route to an IGW.
- A **private subnet** does not have a direct route to an IGW.
- An **isolated subnet** has no route to destinations outside its VPC.

Every subnet is associated with exactly one route table at a time. If no explicit association exists, it uses the VPC's main route table.

A route table contains destination-and-target entries. The VPC's local route allows communication within the VPC CIDR. A default IPv4 route, `0.0.0.0/0`, represents destinations not matched by a more specific route.

## 3. Architecture overview

The diagram below shows the common building blocks. It deliberately separates administrative access, general outbound access, and private access to S3.

```mermaid
flowchart TB
    Internet((Public Internet))
    Admin[Administrator]
    S3[(Amazon S3)]

    subgraph VPC["VPC: 10.1.0.0/16"]
      IGW[Internet Gateway]

      subgraph Public["Public subnet: 10.1.2.0/24"]
        Bastion[Bastion / Jump host]
        NAT[NAT device<br/>NAT Instance or NAT Gateway]
      end

      subgraph Private["Private subnet: 10.1.1.0/24"]
        App[Private application EC2]
        DB[(Private database)]
      end

      Endpoint[S3 Gateway VPC Endpoint]
    end

    Admin -->|SSH or Session Manager path| Bastion
    Bastion -->|Administrative connection| App
    App -->|Default route: 0.0.0.0/0| NAT
    NAT --> IGW
    IGW --> Internet
    Internet --> S3
    App -->|S3 prefix-list route| Endpoint
    Endpoint --> S3
    App --> DB
```

The diagram represents alternative paths. An S3 Gateway Endpoint can provide a direct VPC route for S3 traffic while a NAT device handles other internet destinations. The bastion path is for administration; it is not the normal application egress path.

## 4. Internet Gateway: the VPC's internet connection

An Internet Gateway is a horizontally scaled, redundant VPC component that provides a target for internet routes. It must be attached to the VPC.

A typical public subnet route table contains:

| Destination | Target | Meaning |
|---|---|---|
| `10.1.0.0/16` | `local` | Route traffic within the VPC |
| `0.0.0.0/0` | `igw-...` | Send other IPv4 destinations to the Internet Gateway |

For an IPv4 EC2 instance to communicate directly with the public internet through an IGW, it also needs a public IPv4 address or Elastic IP address. The IGW maps between the instance's private address and its public IPv4 address for internet communication.

**Important:** An IGW attached to a VPC does not automatically make every subnet public. The subnet needs the IGW route, and an instance needs suitable public addressing for direct IPv4 internet connectivity.

### Public subnet traffic flow

1. An EC2 instance initiates a connection to an internet destination.
2. Its subnet route table matches the default route to the IGW.
3. The instance's public IPv4 mapping is used for internet communication.
4. The remote service responds to the public address.
5. The response is mapped back to the instance.

A security group must also allow the required traffic. Routing makes a path possible; it does not grant application-level permission.

## 5. Route tables: the traffic decision point

Think of a route table as a set of directions. For each destination, it selects the matching route with the most specific destination prefix.

Example public route table:

```text
10.1.0.0/16  -> local
0.0.0.0/0    -> igw-xxxxxxxx
```

Example private route table using a NAT device:

```text
10.1.0.0/16  -> local
0.0.0.0/0    -> nat-xxxxxxxx or instance target
```

The VPC local route is normally present automatically. Do not remove it.

A route table is associated with a subnet, not directly with an individual EC2 instance. Therefore, changing the route table can affect every resource in the associated subnet.

## 6. Bastion host: how administrators reach private servers

A bastion host, also called a jump server, is an administrative entry point. An engineer connects to the bastion and then uses it to reach a private resource.

```mermaid
flowchart LR
    Laptop[Administrator workstation]
    Bastion[Bastion host<br/>Public subnet]
    PrivateEC2[Private EC2<br/>Private subnet]

    Laptop -->|SSH to bastion| Bastion
    Bastion -->|SSH to private host| PrivateEC2
```

Typical flow:

1. The administrator connects to the bastion using SSH or an approved access mechanism.
2. The bastion connects to the private EC2 instance over the VPC network.
3. The private EC2 instance does not need a public IP address.

Security design matters:

- Restrict SSH ingress to trusted administrator IP ranges, not `0.0.0.0/0`.
- Use individual identities and managed keys; avoid shared credentials.
- Keep the bastion patched and monitored.
- Restrict the bastion security group's egress to required private destinations and ports.
- Consider AWS Systems Manager Session Manager to avoid exposing inbound SSH and operating a traditional bastion.

**A bastion is not a NAT device.** It provides a controlled administrative path into private infrastructure. It does not automatically provide general outbound internet access to every private instance.

## 7. NAT: how private workloads initiate outbound connections

Network Address Translation changes IP address information in packets. In a common AWS IPv4 egress design, a private instance initiates a connection through a NAT device. The NAT device translates the private source address so that the destination can return traffic through the same device.

A private subnet's route table might contain:

```text
10.1.0.0/16  -> local
0.0.0.0/0    -> NAT device
```

The NAT device is placed in a public subnet whose route table has a default route to the IGW.

### 7.1 Follow one connection

Assume a private EC2 instance has private IP `10.1.1.25` and wants to reach an external HTTPS service.

1. The instance initiates a connection to the destination.
2. The private subnet route table sends the internet-bound packet to the NAT device.
3. The NAT device translates the source address and tracks the connection.
4. The public subnet route table sends the packet to the IGW.
5. The destination responds to the translated address.
6. The NAT device uses connection tracking to reverse the translation and forward the response to `10.1.1.25`.

The private instance initiates the connection. A NAT device does not normally permit an arbitrary external host to initiate a new inbound connection to that private instance.

NAT is not a substitute for security groups, Network ACLs, host firewalls, or application authentication.

## 8. NAT Instance: a self-managed EC2 appliance

A NAT Instance is an EC2 instance configured to perform network address translation and packet forwarding.

It is placed in a public subnet and normally has a public IPv4 address. The private subnet's default route points to the NAT Instance.

```mermaid
flowchart TB
    subgraph VPC["VPC"]
      subgraph Private["Private subnet"]
        Workload[Private EC2<br/>10.1.1.25]
      end
      subgraph Public["Public subnet"]
        NATInstance[NAT Instance<br/>EC2 + Linux forwarding + firewall/NAT rules]
      end
      IGW[Internet Gateway]
    end
    Internet((Internet))

    Workload -->|Default route to instance| NATInstance
    NATInstance -->|Public subnet default route| IGW
    IGW --> Internet
```

A NAT Instance requires several layers of configuration:

1. **AWS source/destination check disabled.** By default, EC2 expects traffic to be destined for or sourced from the instance itself. A forwarding appliance handles packets for other hosts, so source/destination checking must be disabled.
2. **Operating-system IP forwarding enabled.** The Linux kernel must be configured to route packets between interfaces.
3. **NAT/masquerading rules configured.** For example, Linux `iptables` can translate private source addresses on egress.
4. **Forwarding firewall rules configured.** Permit the required forwarded traffic and its return traffic.
5. **Security group configured.** Permit traffic from the private network that needs to use the NAT instance, and permit required egress.
6. **Routes configured.** The NAT instance's subnet routes internet-bound traffic to the IGW; the private subnet routes internet-bound traffic to the NAT instance.

A NAT Instance is operationally your responsibility. You manage its operating system, patching, firewall rules, monitoring, instance sizing, recovery, and availability.

### 8.1 Why disable source/destination checking?

Consider a packet from `10.1.1.25` that arrives at the NAT instance for forwarding. The packet's original source is not the NAT instance itself. AWS source/destination checking is designed to prevent an ordinary EC2 instance from forwarding traffic that it did not originate or that is not destined for it.

Disabling the check allows the instance to act as a network appliance. This AWS setting does not enable Linux forwarding; both the AWS setting and operating-system configuration are required.

### 8.2 Why enable Linux IP forwarding?

The kernel must be allowed to forward packets between network interfaces. On Linux, IPv4 forwarding is controlled by the `net.ipv4.ip_forward` sysctl setting.

### 8.3 Why use masquerading?

Masquerading is a form of source NAT. It rewrites the source address of outgoing packets to an address on the outgoing interface and tracks the mapping so response traffic can be returned to the original host.

The exact firewall implementation depends on the operating system and firewall framework. Amazon Linux 2023 does not include the legacy `iptables` service setup by default; install and configure the required packages and persistence mechanism deliberately. Validate the rules after reboot rather than assuming a successful user-data run means the NAT path is operational.

## 9. NAT Gateway: AWS-managed outbound IPv4 translation

A NAT Gateway provides managed network address translation for private IPv4 workloads. For public internet access, create a **public NAT Gateway** in a public subnet and associate an Elastic IP address with it. The public subnet must have a route to the IGW. Private subnet route tables send internet-bound IPv4 traffic to the NAT Gateway.

```mermaid
flowchart TB
    subgraph VPC["VPC"]
      subgraph Private["Private subnet"]
        App[Private EC2]
      end
      subgraph Public["Public subnet"]
        NATGW[AWS NAT Gateway<br/>Elastic IP]
      end
      IGW[Internet Gateway]
    end
    Internet((Internet))
    App -->|0.0.0.0/0 -> NAT Gateway| NATGW
    NATGW -->|Public subnet route -> IGW| IGW
    IGW --> Internet
```

AWS manages the NAT Gateway infrastructure. You do not log into it, patch an operating system, install `iptables`, or manage the underlying host.

However, managed does not mean design-free. You still choose its subnet, connectivity type, Elastic IP, route-table associations, security boundaries around workloads, and availability strategy.

### 9.1 Availability Zone design

A NAT Gateway is created in a specific AZ. If private workloads in multiple AZs route through one NAT Gateway in another AZ, they depend on that AZ and may incur cross-AZ data transfer charges.

A common production pattern is to deploy a NAT Gateway in each AZ that contains private workloads and route each private subnet to the NAT Gateway in the same AZ. This improves AZ-level resilience and avoids unnecessary cross-AZ routing.

## 10. NAT Instance vs NAT Gateway vs Bastion

| Dimension | Bastion host | NAT Instance | NAT Gateway |
|---|---|---|---|
| Primary purpose | Administrative access | Outbound connectivity for private IPv4 workloads | Outbound connectivity for private IPv4 workloads |
| Form | Usually EC2 | EC2 configured as a network appliance | AWS-managed service |
| Main traffic direction | Admin to private resource | Private workload initiates outbound flow | Private workload initiates outbound flow |
| Linux forwarding setup | Not normally | Required | Not customer-managed |
| NAT rules | Not normally | Customer configures | AWS managed |
| Source/destination check | Normally enabled | Disabled | Not applicable to customer EC2 |
| OS patching | Customer-managed | Customer-managed | No customer-managed OS |
| Availability design | Customer-managed | Customer-managed | AZ-scoped service; design per-AZ resilience |
| Typical route target | Not a default egress route | Instance ID | NAT Gateway ID |

**Decision shortcut:**

- Need controlled administrator access into private infrastructure? Consider Systems Manager Session Manager or a bastion.
- Need general outbound IPv4 connectivity from private subnets and want a managed service? Consider NAT Gateway.
- Need a self-managed, customizable NAT appliance and accept the operational burden? Consider NAT Instance.
- Need only S3 or DynamoDB access? Consider a gateway VPC endpoint before paying for NAT data processing.

## 11. VPC Endpoints: private access to supported AWS services

A VPC endpoint provides a path from a VPC to supported AWS services without requiring the workload to use a NAT device or Internet Gateway for that service path.

For S3 and DynamoDB, AWS offers **gateway endpoints**. A gateway endpoint adds a route to selected subnet route tables. The route destination is an AWS-managed prefix list for the service, and the target is the endpoint.

Example private route table:

| Destination | Target |
|---|---|
| `10.1.0.0/16` | `local` |
| S3 managed prefix list | S3 gateway endpoint |
| `0.0.0.0/0` | NAT Gateway (if general internet egress is required) |

Route selection uses the most specific matching prefix. S3 traffic follows the S3 prefix-list route, while other internet-bound IPv4 traffic follows the default route to NAT.

Gateway endpoints have no additional hourly or data-processing charge. Endpoint policies and S3 bucket policies can further restrict which resources and actions are allowed. A gateway endpoint does not provide general internet access.

## 12. Putting the options together: a more realistic application design

A production VPC may use more than one of these patterns:

- A public Application Load Balancer receives application traffic.
- Application EC2 instances or containers run in private subnets.
- Database instances run in isolated or tightly restricted private subnets.
- Systems Manager provides administrative access without a publicly exposed SSH bastion.
- NAT Gateways provide outbound access for package repositories or third-party APIs.
- S3 Gateway Endpoints provide a direct VPC route for S3 traffic.

```mermaid
flowchart TB
    Users((Users))
    Internet((Internet))
    S3[(Amazon S3)]
    SSM[AWS Systems Manager]

    subgraph VPC["Production VPC"]
      IGW[Internet Gateway]
      subgraph PublicAZA["Public subnet - AZ A"]
        ALB[Public Application Load Balancer]
        NAT_A[NAT Gateway - AZ A]
      end
      subgraph PrivateAZA["Private application subnet - AZ A"]
        APP_A[Application workload A]
      end
      subgraph PrivateAZB["Private application subnet - AZ B"]
        APP_B[Application workload B]
        NAT_B[NAT Gateway - AZ B]
      end
      subgraph Data["Private data subnets"]
        DB[(Database)]
      end
      S3EP[S3 Gateway Endpoint]
    end

    Users --> ALB
    ALB --> APP_A
    ALB --> APP_B
    APP_A --> NAT_A
    APP_B --> NAT_B
    NAT_A --> IGW
    NAT_B --> IGW
    IGW --> Internet
    APP_A --> S3EP
    APP_B --> S3EP
    S3EP --> S3
    SSM -. managed session .-> APP_A
    SSM -. managed session .-> APP_B
    APP_A --> DB
    APP_B --> DB
```

This is an illustrative logical design, not a complete deployable diagram. A real design must also specify load-balancer subnets, security-group relationships, health checks, database subnet groups, endpoint policies, DNS, IAM roles, logging, and failure handling.

## 13. Security: routing is not authorization

A route table answers: **Where should this packet go?**

A security group answers: **Is this traffic allowed for this network interface?**

A Network Access Control List (Network ACL) is a stateless subnet-level filter. Security groups are stateful and attached to network interfaces. Neither replaces application authentication and authorization.

For a private application tier:

- Do not assign public IPs unless the design requires them.
- Allow inbound application traffic only from the intended load balancer or trusted callers.
- Allow outbound traffic only to required destinations where practical.
- Use IAM roles for AWS API access rather than static credentials.
- Use endpoint and bucket policies to constrain S3 access.
- Enable VPC Flow Logs where useful for network-level investigation.
- Treat a NAT device as an egress path, not as a complete security control.

## 14. Troubleshooting checklist

When a private instance cannot reach an external service, inspect the path in order.

1. **Subnet route table:** Is the subnet associated with the intended route table?
2. **Destination route:** Is there a matching route to the NAT device or endpoint?
3. **NAT placement:** Is the NAT device in a public subnet with a route to the IGW?
4. **Public addressing:** For a public NAT Gateway, is an Elastic IP associated? For a NAT Instance, does it have suitable public addressing?
5. **NAT Instance settings:** Is source/destination checking disabled? Is Linux IP forwarding enabled? Are forwarding and masquerade rules present and persistent?
6. **Security groups:** Do the workload and NAT device allow the required traffic?
7. **Network ACLs:** Do stateless rules allow both request and return traffic?
8. **DNS:** Can the instance resolve the service hostname?
9. **Service permissions:** Does the workload's IAM role and the destination resource policy permit the operation?
10. **Application/job:** Is the upload process running, and does its log show a network error, authentication error, or application error?

Useful checks on a Linux workload include:

```bash
ip route
getent hosts s3.<region>.amazonaws.com
curl -I https://example.com
```

For S3, test with the AWS CLI and the instance's intended IAM role:

```bash
aws sts get-caller-identity
aws s3 ls s3://<bucket-name>/
```

A successful TCP connection proves transport reachability to that endpoint and port; it does not prove that DNS, TLS, IAM authorization, bucket policy, or the upload application is correct.

## 15. Cost and production trade-offs

Architecture decisions should account for both direct service charges and operational effort.

- **NAT Gateway:** billed by availability duration and data processed, with data-transfer charges potentially applying. Deploying one per AZ improves resilience but increases fixed cost.
- **NAT Instance:** EC2, storage, and data-transfer charges apply. Engineering time for patching, monitoring, scaling, failover, and incident response is also a cost.
- **S3 Gateway Endpoint:** no additional hourly or data-processing charge for the gateway endpoint itself. It can reduce reliance on NAT for S3 traffic.
- **Bastion host:** EC2 and storage costs plus the operational overhead of securing and maintaining an administrative entry point. Systems Manager may be a better fit depending on requirements.

Do not choose a NAT Instance solely because its EC2 hourly price appears lower. Compare total cost of ownership, reliability requirements, traffic volume, and the team's ability to operate it.

## 16. Architecture decision guide

| Requirement | Candidate design | Why |
|---|---|---|
| Engineers need shell access to private EC2 | Systems Manager Session Manager; bastion if justified | Controlled administrative access |
| Private workloads need arbitrary IPv4 internet egress | NAT Gateway | Managed egress service |
| Small lab needs to demonstrate NAT internals | NAT Instance | Makes forwarding, translation, and routing explicit |
| Workloads only need S3 | S3 Gateway Endpoint | Service-specific VPC route without NAT |
| Multi-AZ production application needs egress | NAT Gateway per AZ, where required | Reduces cross-AZ dependency |
| Database should not have internet egress | Isolated subnet or explicit restricted routes | Minimize unnecessary network paths |

## 17. Knowledge check

Try answering these without looking back:

1. What makes a subnet public: its name, its public IP assignment setting, or its route table?
2. Why does an EC2 instance in a public subnet still need a public IPv4 address for direct IPv4 internet connectivity through an IGW?
3. Why is a bastion host not a replacement for NAT?
4. What two separate settings are required for a NAT Instance to forward packets: one in AWS and one in Linux?
5. Why should a NAT Gateway usually be deployed per AZ for workloads that require AZ-level resilience?
6. If a private workload only needs S3, what AWS networking feature may remove the need for NAT on that traffic?
7. Does a successful route guarantee that the application request is authorized?

### Answers

1. The subnet's associated route table: a route to an IGW makes it public.
2. The IGW needs public IPv4 mapping to enable direct IPv4 internet communication.
3. A bastion is an administrative entry point; NAT provides outbound source translation for workload connections.
4. Disable EC2 source/destination checking and enable Linux IP forwarding, in addition to NAT/firewall rules.
5. A NAT Gateway is AZ-scoped; per-AZ placement reduces dependency on another AZ and can avoid cross-AZ routing.
6. An S3 Gateway VPC Endpoint.
7. No. Routing, security controls, DNS, IAM, resource policies, TLS, and application behavior are separate concerns.

## 18. Key takeaways

- A VPC is the network boundary; subnets divide its address space.
- A subnet is public because its route table has a route to an Internet Gateway.
- A public IPv4 address and a route to the IGW are both relevant for direct IPv4 internet access.
- A bastion host is for controlled administrative access.
- NAT allows private IPv4 workloads to initiate outbound connections without assigning public IPs to those workloads.
- NAT Instance is self-managed; NAT Gateway is AWS-managed.
- VPC endpoints provide service-specific private connectivity; an S3 Gateway Endpoint is often a better fit when S3 is the only required destination.
- A successful network path is not the same as an authorized application operation.

The most useful design question is not “Which AWS service should I create?” It is: **Who needs to initiate communication, what destination do they need, should the path be public or private, and how should the return traffic be handled?**

## References

- [AWS: What is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [AWS: Enable internet access using an Internet Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)
- [AWS: Subnet route tables](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-route-tables.html)
- [AWS: Example routing options](https://docs.aws.amazon.com/vpc/latest/userguide/route-table-options.html)
- [AWS: NAT Gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [AWS: NAT Gateway scenarios and Availability Zone considerations](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-scenarios.html)
- [AWS: Gateway VPC Endpoints for S3 and DynamoDB](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
- [AWS: Example VPC with private subnets and NAT](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html)

---

**GitHub implementation:** `aws/02-vpc-networking/`  
**Publication status:** Draft for technical review before publishing to Medium.
