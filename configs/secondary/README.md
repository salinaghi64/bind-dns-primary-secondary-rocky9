# Secondary DNS Server (NS2)

## Overview

This directory contains the BIND configuration example for the Secondary DNS server in the MCloud DNS infrastructure lab.

## Server Information

| Parameter | Value |
|---|---|
| Hostname | NS2 |
| Role | Secondary DNS |
| Operating System | Rocky Linux 9 |
| DNS Software | BIND |
| IP Address | 192.168.56.111 |
| Primary DNS | 192.168.56.110 |
| Domain | mcloud.local |

## Configuration Details

The Secondary DNS server receives zone data from the Primary DNS server using DNS Zone Transfer.

Key configuration:

- Zone type: `secondary`
- Primary server: `192.168.56.110`
- Zone file: `db.mcloud.local`
- DNS port: `53`
- Recursion: Disabled
- Query access: Local network

## Zone Synchronization

The Secondary server synchronizes the `mcloud.local` zone from NS1.

The current zone serial observed on NS2:

`2026121703`

## Validation

The following commands were used to validate the Secondary DNS service:

```bash
rndc zonestatus mcloud.local

dig @192.168.56.111 www.mcloud.local A +norecurse
```

### Validation Results

- Zone type: Secondary
- Zone status: Successfully loaded
- Serial: `2026121703`
- DNS response: `NOERROR`
- Authoritative response: `aa`
- Resolved address: `192.168.56.168`

## Project Scope

This configuration is part of a Forward DNS implementation using BIND on Rocky Linux 9.
