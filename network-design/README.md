# Network Design

This folder contains the proposed secure network architecture
for the Jordan Islamic Bank Mobile Banking Application.

## Contents
- Secure Network Architecture
- Network Topology
- Network Segmentation
- Security Zones

## Network Topology

![Network Topology](Network-Topology.png.png)

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| Edge-Router | G0/0 | 192.168.10.1 | 255.255.255.0 | N/A |
| Edge-Router | G0/1 | 192.168.20.1 | 255.255.255.0 | N/A |
| Edge-Router | G0/2 | 192.168.30.1 | 255.255.255.0 | N/A |
| Customer-1 | Fa0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| Customer-2 | Fa0 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| Application-Server | Fa0 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| Database-Server | Fa0 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |

## VLAN Table

| VLAN ID | Name | Network | Switch Ports |
|---|---|---|---|
| 10 | Customers | 192.168.10.0/24 | Fa0/1, Fa0/2, Gi0/1 |
| 20 | Application | 192.168.20.0/24 | Fa0/1, Gi0/1 |
| 30 | Database | 192.168.30.0/24 | Fa0/1, Gi0/1 |

## Network Security Design

- VLANs separate the customer, application, and database networks.
- Customers can access the application server through HTTPS port 443.
- Direct customer access to the database network is blocked.
- The application server is allowed to reach the database server through the router.
- ACLs enforce network access restrictions.
