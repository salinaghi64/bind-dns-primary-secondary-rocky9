# Primary DNS Server Configuration

## Server Information

| Parameter | Value |
|---|---|
| Hostname | ns1.mcloud.local |
| Role | Primary DNS Server |
| IP Address | 192.168.56.110 |
| Operating System | Rocky Linux 9 |
| DNS Software | BIND |

## Configuration Files

| File | Description |
|---|---|
| `named.conf` | Main BIND configuration |
| `db.mcloud.local` | Forward DNS zone file |

## Forward DNS Zone

- Zone Name: `mcloud.local`
- Zone Type: Primary (Master)
- Zone File: `/var/named/zones/db.mcloud.local`
- Secondary DNS: `192.168.56.111`

## DNS Records

| Hostname | Record Type | Address |
|---|---|---|
| ns1.mcloud.local | A | 192.168.56.110 |
| ns2.mcloud.local | A | 192.168.56.111 |
| www.mcloud.local | A | 192.168.56.168 |
| ftp.mcloud.local | A | 192.168.56.200 |

## Primary DNS Responsibilities

- Hosting the original Forward DNS zone.
- Managing DNS resource records.
- Maintaining the SOA Serial Number.
- Allowing authorized zone transfers to NS2.
- Sending DNS NOTIFY messages to the Secondary server.

## Validation Commands

```bash
named-checkconf
named-checkzone mcloud.local /var/named/zones/db.mcloud.local
systemctl status named
rndc zonestatus mcloud.local
```

## Notes

This directory contains the configuration examples for the Primary DNS server used in the Rocky Linux 9 DNS lab.

Only Forward DNS is included in this project.
