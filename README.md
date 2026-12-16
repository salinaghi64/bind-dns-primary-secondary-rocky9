# BIND DNS – Primary & Secondary on Rocky Linux

A hands-on project for deploying and configuring Primary and Secondary DNS servers using BIND on Rocky Linux.

## Project Overview

This project demonstrates the deployment of a DNS infrastructure using BIND on Rocky Linux 9.

The lab consists of two DNS servers configured to provide authoritative DNS services for the internal domain `mcloud.local`.

## Lab Environment

| Component | Details |
|---|---|
| Operating System | Rocky Linux 9 |
| DNS Software | BIND |
| Virtualization | VirtualBox |
| DNS Domain | mcloud.local |
| Network | 192.168.56.0/24 |

## Network Architecture

| Hostname | Role | IP Address |
|---|---|---|
| ns1.mcloud.local | Primary DNS | 192.168.56.110 |
| ns2.mcloud.local | Secondary DNS | 192.168.56.111 |

## Project Objectives

- Install and configure BIND.
- Configure Primary DNS.
- Configure Secondary DNS.
- Create forward DNS zones.
- Configure DNS zone transfers.
- Implement DNS synchronization.
- Verify DNS resolution using dig and nslookup.
- Troubleshoot DNS services and zone transfer issues.

## Planned DNS Records

| Host | Record Type | Address |
|---|---|---|
| ns1.mcloud.local | A | 192.168.56.110 |
| ns2.mcloud.local | A | 192.168.56.111 |

## Project Structure

Documentation, configuration examples, test results, and troubleshooting notes will be added as the lab progresses.

## Project Status

In Progress 🚧
