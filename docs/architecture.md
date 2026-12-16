# DNS Lab Architecture

## 1. Overview

This document describes the network architecture of the BIND DNS Primary and Secondary lab.

The infrastructure consists of two Rocky Linux DNS servers operating in the same private network.

## 2. Network Topology

| Hostname | DNS Role | IP Address |
|---|---|---|
| ns1.mcloud.local | Primary DNS | 192.168.56.110/24 |
| ns2.mcloud.local | Secondary DNS | 192.168.56.111/24 |

## 3. DNS Domain

- Domain: `mcloud.local`
- Primary Name Server: `ns1.mcloud.local`
- Secondary Name Server: `ns2.mcloud.local`

## 4. Network Details

- Network Address: `192.168.56.0/24`
- Primary DNS IP: `192.168.56.110`
- Secondary DNS IP: `192.168.56.111`
- Virtualization Platform: VirtualBox

## 5. Communication Flow

The Primary DNS server hosts the authoritative zone.

The Secondary DNS server obtains zone data from the Primary DNS server through DNS zone transfers.

DNS clients can query either server for name resolution.

## 6. Project Goals

- Configure authoritative DNS services.
- Implement Primary and Secondary DNS.
- Configure and verify zone transfers.
- Test DNS resolution.
- Document troubleshooting procedures.

## 7. Project Status

In Progress
