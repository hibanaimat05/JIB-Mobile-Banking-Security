# JIB-Mobile-Banking-Security
Information Security Risk Assessment, Secure Network Design, and Practical Implementation for Jordan Islamic Bank's Islami Mobile Application.

## Project Overview
This project focuses on the security of Jordan Islamic Bank's Islami Mobile application.

## Practical Implementation
The network was designed and implemented using Cisco Packet Tracer.

- Network topology and IP addressing.
- Router and switch configuration.
- VLAN 10: Customers.
- VLAN 20: Application Server.
- VLAN 30: Database Server.
- Access Control Lists (ACLs).
- HTTPS access through port 443.
- HTTP access restriction.
- Database network protection.
- Connectivity and security testing.

## Security Testing Results

| Test | Result |
|---|---|
| Customer to Application via HTTPS | Allowed |
| Customer to Application via HTTP | Blocked |
| Customer to Application via Ping | Blocked |
| Customer to Database via Ping | Blocked |
| Application to Database via Ping | Allowed |

## Repository Structure

- `docs/` - Project reports and Cisco certificate.
- `network-design/` - Network architecture.
- `packet-tracer/` - Cisco Packet Tracer implementation.
- `screenshots/` - Configuration and testing evidence.

## Tools Used

- Cisco Packet Tracer
- GitHub
- Microsoft Word
