# Cloud Fundamentals and Networking Notes

Revision notes on the core cloud categories and what happens, step by step, when a user opens a cloud-hosted app. Examples use AWS, with Azure and Google Cloud equivalents.

## Contents

1. [The four core categories](#1-the-four-core-categories)
2. [Networking terms](#2-networking-terms)
3. [The example architecture](#3-the-example-architecture)
4. [Full request flow](#4-full-request-flow)
5. [Public and private subnets](#5-public-and-private-subnets)
6. [Security groups](#6-security-groups)
7. [CIDR basics](#7-cidr-basics)
8. [AWS, Azure and Google Cloud names](#8-aws-azure-and-google-cloud-names)
9. [Common mistakes](#9-common-mistakes)
10. [Revision questions](#10-revision-questions)

---

## 1. The four core categories

| Category | What it does | AWS | Azure | Google Cloud |
|---|---|---|---|---|
| Compute | Runs your code | EC2, ECS, Lambda | Virtual Machines, Functions | Compute Engine, Cloud Run |
| Storage | Holds files such as photos and videos | S3 | Blob Storage | Cloud Storage |
| Databases | Holds organized data you can query | RDS, DynamoDB | Azure SQL Database, Cosmos DB | Cloud SQL, Firestore |
| Networking | Connects resources and controls traffic | VPC | VNet | VPC |

Some services sit outside these four:

- **Messaging** (Amazon SQS, Google Pub/Sub): passes messages between parts of an app.
- **Data warehouse** (Google BigQuery): analyzes very large datasets. It is not meant to be an app's everyday database.

---

## 2. Networking terms

| Term | Meaning |
|---|---|
| **VPC / VNet** | Your private, isolated network in the cloud. It has its own IP address range. |
| **Subnet** | A smaller IP range inside the VPC. Resources such as servers and databases are placed in it. |
| **IP address** | The numeric address of a machine on a network. Private IPs work inside the VPC; public IPs are reachable from the internet. |
| **Port** | A number that identifies a service on a machine. |
| **DNS** | Translates a domain name into an IP address. |
| **Internet gateway** | Connects the VPC to the internet. |
| **Route table** | Rules that decide where traffic leaving a subnet goes. |
| **Load balancer** | Receives requests and spreads them across healthy servers. |
| **Security group** | Firewall rules attached to a resource such as a server or database. |
| **NAT gateway** | Lets private machines start connections to the internet, without letting the internet start connections to them. |
| **CDN** | Caches files in locations close to users, for example CloudFront. |

**Ports to remember**

| Port | Used for |
|---|---|
| 22 | SSH |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MySQL |
| 5432 | PostgreSQL |

---

## 3. The example architecture

A photo app called `photoapp.com`:

```mermaid
flowchart TD
    U[User's browser] -->|1. Look up domain| D[DNS]
    U -->|2. HTTPS request, port 443| IGW[Internet gateway]
    U -->|8. Download photos| CDN[CloudFront CDN]
    CDN --> S3[(S3 photo storage)]

    subgraph VPC["VPC 10.0.0.0/16"]
        IGW --> LB
        subgraph PUB["Public subnet 10.0.1.0/24"]
            LB[Load balancer]
        end
        subgraph APP["Private subnet 10.0.2.0/24"]
            S1[App server 10.0.2.15]
            S2[App server 10.0.2.16]
        end
        subgraph DATA["Private subnet 10.0.3.0/24"]
            DB[(MySQL on RDS 10.0.3.20)]
        end
        LB --> S1
        LB --> S2
        S1 -->|port 3306| DB
        S2 -->|port 3306| DB
    end
```

| Part | Service | Category | Location |
|---|---|---|---|
| Load balancer | Application Load Balancer | Networking | Public subnet |
| App servers | EC2 | Compute | Private subnet |
| Database | RDS (MySQL) | Database | Private subnet |
| Photos | S3 | Storage | Outside your subnets, run by AWS |

> **Simplified:** this shows one subnet of each type. Real setups repeat them across at least two Availability Zones, so the app survives if one zone fails. An AWS Application Load Balancer normally requires subnets in at least two zones.

---

## 4. Full request flow

The user opens `https://photoapp.com/myphotos`.

1. **DNS lookup.** The browser asks for the IP address of `photoapp.com` and gets a public IP of the load balancer.

2. **Request sent.** The browser opens an HTTPS connection on port 443 and sends:

   ```http
   GET /myphotos HTTP/1.1
   Host: photoapp.com
   Cookie: session=...
   ```

3. **Entering the VPC.** The request comes in through the internet gateway.

4. **Load balancer.** Its security group allows port 443. It picks a healthy server, such as `10.0.2.15`, and forwards the request.

5. **App server.** Its security group accepts traffic only from the load balancer. The code checks the login session, identifies user 101, and works out that it needs that user's photo list.

6. **Database query.** The server connects to `10.0.3.20` on port 3306 and runs:

   ```sql
   SELECT caption, s3_key FROM photos WHERE user_id = 101;
   ```

   The result contains captions and file locations, not the image files:

   | caption | s3_key |
   |---|---|
   | Goa trip | users/101/goa.jpg |
   | Birthday | users/101/birthday.jpg |

7. **Response.** The server builds the page with links to the photos. The page returns through the load balancer to the browser.

8. **Photos load.** The browser uses the links to fetch the images from the CDN. If the CDN has no cached copy, it gets the image from S3.

**In one line:** Browser → DNS → internet gateway → load balancer → app server → database, then back the same way. Photos come separately from the CDN and S3.

### Why photos are not stored in the database

- Object storage such as S3 is cheaper for large files.
- The database stays smaller and faster.
- Browsers can download files without using app server capacity.

---

## 5. Public and private subnets

The difference is **routing**.

| | Public subnet | Private subnet |
|---|---|---|
| Route to the internet gateway | Yes | No |
| Internet can start a connection | Yes, if the resource has a public IP and its firewall allows it | No |
| Typical resources | Load balancer, NAT gateway | App servers, databases |

**Public subnet route table**

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local (stay inside the VPC) |
| 0.0.0.0/0 | Internet gateway |

**Private subnet route table**

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local (stay inside the VPC) |
| 0.0.0.0/0 | NAT gateway (only if outbound internet access is needed) |

`0.0.0.0/0` means "every other IPv4 address". The most specific matching route is used, so traffic inside the VPC stays local.

A server in a private subnet might need the NAT gateway to download software updates.

---

## 6. Security groups

Each layer accepts traffic only from the layer before it.

| Resource | Allowed inbound port | Allowed source |
|---|---|---|
| Load balancer | 443 | Anywhere (`0.0.0.0/0`) |
| App servers | 8080 (example app port) | Load balancer's security group |
| Database | 3306 | App servers' security group |

- Security groups are **stateful**: if a request is allowed in, its reply is allowed out automatically.
- AWS also has **network ACLs**, which apply to a whole subnet and are **stateless**, so replies need their own rule.

The database therefore has two protections: no route from the internet, and a security group that accepts only the app servers.

---

## 7. CIDR basics

CIDR notation describes a range of IP addresses. An IPv4 address has 32 bits, and the number after `/` says how many are fixed.

**Number of addresses = 2^(32 − prefix)**

| CIDR | Addresses | Range |
|---|---|---|
| 10.0.0.0/16 | 65,536 | 10.0.0.0 to 10.0.255.255 |
| 10.0.1.0/24 | 256 | 10.0.1.0 to 10.0.1.255 |
| 10.0.1.0/28 | 16 | 10.0.1.0 to 10.0.1.15 |

- A **larger** number after `/` means a **smaller** range.
- Subnet ranges must fit inside the VPC range and must not overlap.
- AWS reserves 5 addresses in every subnet, so a `/24` has 251 usable addresses.

---

## 8. AWS, Azure and Google Cloud names

| Concept | AWS | Azure | Google Cloud |
|---|---|---|---|
| Private network | VPC | VNet | VPC |
| HTTP load balancer | Application Load Balancer | Application Gateway | Application Load Balancer |
| Resource firewall | Security group | Network security group | VPC firewall rules |
| DNS | Route 53 | Azure DNS | Cloud DNS |
| CDN | CloudFront | Azure Front Door | Cloud CDN |
| Outbound access for private machines | NAT gateway | NAT Gateway | Cloud NAT |

**Scope difference:** AWS VPCs and Azure VNets belong to one region. A Google Cloud VPC is global, with regional subnets.

---

## 9. Common mistakes

| Mistake | Correct |
|---|---|
| Subnets are storage or databases | A subnet is an IP range. Databases are placed inside one. |
| VPC and subnet mean the same thing | The VPC is the whole network. Subnets are divisions of it. |
| S3 buckets sit in your subnet | S3 is run by AWS outside your subnets. |
| The database returns the photos | It returns their locations. The files come from S3 or the CDN. |
| A public subnet makes everything in it reachable | The resource also needs a public IP and a firewall rule that allows the traffic. |
| VPC and VNet are different ideas | They are different provider names for a private cloud network. |

---

## 10. Revision questions

<details>
<summary>1. What is the difference between a VPC and a subnet?</summary>

A VPC is the whole private network. A subnet is a smaller IP range inside it where resources are placed.
</details>

<details>
<summary>2. What makes a subnet public?</summary>

Its route table has a route to an internet gateway.
</details>

<details>
<summary>3. Why is the database in a private subnet?</summary>

So that nobody on the internet can connect to it directly. Only the app servers need access.
</details>

<details>
<summary>4. What does the load balancer do?</summary>

It receives user requests and spreads them across healthy app servers.
</details>

<details>
<summary>5. What does DNS return in the example?</summary>

A public IP address of the load balancer, not of the app server or database.
</details>

<details>
<summary>6. How can a private server download updates?</summary>

Through a NAT gateway, which allows outbound connections but not connections started from the internet.
</details>

<details>
<summary>7. How many addresses are in a /24, and how many can you use on AWS?</summary>

256 in total. AWS reserves 5, leaving 251.
</details>

<details>
<summary>8. Describe the full request flow from memory.</summary>

DNS lookup → HTTPS request → internet gateway → load balancer → app server → database query → response through the load balancer → browser downloads photos from the CDN or S3.
</details>
