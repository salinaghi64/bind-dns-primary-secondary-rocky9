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
| `db.192.168.56` | Reverse DNS zone file |

## Responsibilities

The Primary DNS server is responsible for:

- Hosting the original DNS zone data.
- Managing DNS resource records.
- Maintaining the SOA Serial Number.
- Allowing authorized zone transfers to NS2.
- Sending DNS NOTIFY messages to the Secondary server.

## Zone Information

- Forward Zone: `mcloud.local`
- Reverse Zone: `56.168.192.in-addr.arpa`

## Validation Commands

```bash
named-checkconf
named-checkzone mcloud.local /var/named/zones/db.mcloud.local
systemctl status named
rndc zonestatus mcloud.local
```

## Notes

The configuration files in this directory represent the Primary DNS server configuration used in the Rocky Linux 9 lab.
