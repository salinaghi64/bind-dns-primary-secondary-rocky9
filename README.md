
# BIND DNS – Primary & Secondary on Rocky Linux

A hands-on project for deploying and configuring Primary and Secondary DNS servers using BIND on Rocky Linux.

## Project Overview

This project demonstrates the deployment and configuration of a DNS infrastructure using BIND on Rocky Linux.

The lab consists of two DNS servers:

- **NS1:** Primary DNS Server
- **NS2:** Secondary DNS Server

The main objective is to configure DNS zones, implement zone transfers, and verify DNS resolution between the two servers.

## Lab Environment

| Component | Details |
|---|---|
| Operating System | Rocky Linux |
| DNS Software | BIND |
| Virtualization | VirtualBox |
| Network | 192.168.56.0/24 |

## Network Topology

| Hostname | Role | IP Address |
|---|---|---|
| NS1 | Primary DNS | 192.168.56.110/24 |
| NS2 | Secondary DNS | 192.168.56.111/24 |

Both DNS servers are configured within the same private network.

## Project Objectives

- Install and configure BIND DNS.
- Configure a Primary DNS server.
- Configure a Secondary DNS server.
- Create and manage DNS zones.
- Configure DNS zone transfers.
- Verify DNS resolution and synchronization.
- Troubleshoot DNS service and connectivity issues.
-
## DNS Domain & Host Configuration

The lab uses the following internal DNS domain:

**Domain:** `mcloud.local`

### DNS Servers

| Hostname | Role | IP Address |
|---|---|---|
| ns1.mcloud.local | Primary DNS | 192.168.56.110 |
| ns2.mcloud.local | Secondary DNS | 192.168.56.111 |

### DNS Records

The DNS zone will contain the following records:

- `ns1.mcloud.local` → 192.168.56.110
- `ns2.mcloud.local` → 192.168.56.111
- Primary and Secondary Name Server (NS) records for `mcloud.local`


## Project Status

In Progress 🚧

