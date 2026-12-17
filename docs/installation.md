# BIND DNS Server Installation and Configuration

## 1. Project Overview

This document describes the installation and initial configuration of BIND DNS servers on Rocky Linux 9.

The lab consists of two authoritative DNS servers configured to provide Primary and Secondary DNS services for the `mcloud.local` domain.

## 2. Lab Environment

| Component | Primary DNS (NS1) | Secondary DNS (NS2) |
|---|---|---|
| Operating System | Rocky Linux 9 | Rocky Linux 9 |
| DNS Software | BIND | BIND |
| Server Role | Primary | Secondary |
| IP Address | 192.168.56.110 | 192.168.56.111 |
| DNS Port | 53 | 53 |

Domain: `mcloud.local`

Network: `192.168.56.0/24`

## 3. Install BIND Packages

Run the following commands on both DNS servers:

```bash
sudo dnf install bind bind-utils -y
```

Check the installed version:

```bash
named -v
```

## 4. Configure the Primary DNS Server (NS1)

Primary server information:

- IP Address: `192.168.56.110`
- Zone: `mcloud.local`
- Zone Type: `master`

The Primary server hosts the authoritative Forward DNS zone.

Main configuration file:

```text
/etc/named.conf
```

Zone file:

```text
/var/named/zones/db.mcloud.local
```

The Primary server allows zone transfers to the Secondary DNS server at `192.168.56.111`.

## 5. Configure the Secondary DNS Server (NS2)

Secondary server information:

- IP Address: `192.168.56.111`
- Primary DNS: `192.168.56.110`
- Zone: `mcloud.local`
- Zone Type: `secondary`

The Secondary server receives zone data from NS1 through DNS Zone Transfer.

## 6. Configure Firewall

If firewalld is enabled, allow DNS traffic on both servers:

```bash
sudo firewall-cmd --permanent --add-service=dns
sudo firewall-cmd --reload
```

Verify the firewall configuration:

```bash
sudo firewall-cmd --list-services
```

## 7. Validate BIND Configuration

On the Primary server:

```bash
sudo named-checkconf
sudo named-checkzone mcloud.local /var/named/zones/db.mcloud.local
```

On both servers, check the service:

```bash
sudo systemctl enable --now named
sudo systemctl status named
```

## 8. Test DNS Resolution

Test the Primary DNS server:

```bash
dig @192.168.56.110 www.mcloud.local A +norecurse
```

Test the Secondary DNS server:

```bash
dig @192.168.56.111 www.mcloud.local A +norecurse
```

Expected result:

```text
status: NOERROR
www.mcloud.local. IN A 192.168.56.168
```

## 9. Verify Zone Status

On NS1:

```bash
rndc zonestatus mcloud.local
```

On NS2:

```bash
rndc zonestatus mcloud.local
```

The Primary server should report the zone type as `primary`, and the Secondary server should report it as `secondary`.

## 10. Project Scope

This project implements an authoritative Forward DNS infrastructure using BIND on Rocky Linux 9.

The lab covers:

- BIND installation
- Primary DNS configuration
- Secondary DNS configuration
- Forward DNS zone management
- DNS Zone Transfer
- DNS resolution and validation

**Note:** The `.local` domain is used for this isolated lab environment. It is reserved for Multicast DNS and is not recommended for production DNS naming.
