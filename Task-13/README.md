# Task 13 – Zone-Based Policy Firewall (ZBF)

## Project Overview

This project demonstrates the implementation of a **Zone-Based Policy Firewall (ZBF)** using Cisco Packet Tracer.

The network is divided into three security zones: INTERNAL, EXTERNAL, and DMZ. The firewall is configured to control traffic between these zones according to defined security policies.

## Network Topology

The network consists of:

- 1 Cisco 2911 Router.
- 3 Cisco 2960 Switches.
- 3 Internal Laptops.
- 3 External Laptops.
- 3 DMZ Servers (Web, DNS, and FTP).

### Security Zones

| Zone | Network Address | Description |
|---|---|---|
| INTERNAL | 192.168.10.0/24 | Internal network devices |
| DMZ | 192.168.20.0/24 | Public-facing network services |
| EXTERNAL | 80.80.80.0/24 | External network devices |

## IP Addressing

### Router Interfaces

| Interface | IP Address | Security Zone |
|---|---|---|
| GigabitEthernet 0/0 | 192.168.10.1 | INTERNAL |
| GigabitEthernet 0/1 | 192.168.20.1 | DMZ |
| GigabitEthernet 0/2 | 80.80.80.1 | EXTERNAL |

### DMZ Servers

| Server | IP Address | Default Gateway |
|---|---|---|
| Web Server | 192.168.20.100 | 192.168.20.1 |
| DNS Server | 192.168.20.101 | 192.168.20.1 |
| FTP Server | 192.168.20.102 | 192.168.20.1 |

### Client Devices

**INTERNAL Network**

- Laptop0: 192.168.10.10
- Laptop1: 192.168.10.11
- Laptop2: 192.168.10.12

**EXTERNAL Network**

- Laptop6: 80.80.80.10
- Laptop7: 80.80.80.11
- Laptop8: 80.80.80.12

Subnet Mask: `255.255.255.0`

## Firewall Configuration

The Zone-Based Firewall uses the following Cisco IOS components:

- **Security Zones:** Define the three network security areas.
- **Class Maps:** Identify traffic based on protocols.
- **Policy Maps:** Define actions for matching traffic.
- **Zone Pairs:** Apply firewall policies between source and destination zones.

### Required Security Policies

| Source | Destination | Required Action |
|---|---|---|
| INTERNAL | EXTERNAL | Allow ICMP |
| EXTERNAL | INTERNAL | Block new ICMP connections |
| INTERNAL | DMZ | Allow HTTP, DNS, FTP |
| EXTERNAL | DMZ | Allow HTTP, DNS, FTP |

The firewall uses stateful inspection (`inspect`) to allow reply traffic for permitted sessions.

## DMZ Services

The following services are configured:

| Server | Service | Port |
|---|---|---|
| Web Server | HTTP | TCP 80 |
| DNS Server | DNS | UDP/TCP 53 |
| FTP Server | FTP | TCP 21 |

### DNS Configuration

DNS record:

| Domain Name | IP Address |
|---|---|
| www.lab.local | 192.168.20.100 |

### FTP Configuration

Test account:

- Username: `labuser`
- Password: `lab123`

## Testing & Verification

The following tests are required to verify the firewall configuration:

| Test | Expected Result |
|---|---|
| Internal to External Ping | Allowed |
| External to Internal Ping | Blocked |
| Internal to Web Server | Allowed |
| Internal to DNS Server | Allowed |
| Internal to FTP Server | Allowed |
| External to Web Server | Allowed |
| External to DNS Server | Allowed |
| External to FTP Server | Allowed |

Additional verification:
- HTTP access using a web browser.
- DNS name resolution using `nslookup`.
- FTP authentication using an FTP client.

Actual test results should be recorded after verification in Cisco Packet Tracer.

## Tools & Technologies

- Cisco Packet Tracer
- Cisco IOS CLI
- Zone-Based Policy Firewall
- TCP/IP Networking
- Network Security Concepts

## Project Files

| File | Description |
|---|---|
| `Task-13.pkt` | Cisco Packet Tracer network project |

## Learning Outcomes

- Understanding network security zones.
- Implementing stateful firewall policies.
- Configuring Class Maps and Policy Maps.
- Controlling inter-zone network traffic.
- Configuring and testing network services.
- Troubleshooting network connectivity and firewall behavior.

---

**Project Category:** Network Security

**Platform:** Cisco Packet Tracer

**Part of:** Cisco Packet Tracer Labs & Networking Projects Repository
