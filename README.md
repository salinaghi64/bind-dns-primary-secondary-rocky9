# Linux DNS Server – Primary & Secondary DNS Configuration

## Project Overview

This project demonstrates the deployment and configuration of a Primary and Secondary DNS infrastructure using **BIND (Berkeley Internet Name Domain)** on **Rocky Linux 9**.

The main objective is to build a functional DNS environment, configure DNS zones, enable automatic zone transfers, and verify synchronization between two DNS servers.

The lab is designed as a practical Linux System Administration project, focusing on DNS services, server configuration, troubleshooting, and infrastructure management.

## Project Objectives

- Install and configure BIND DNS Server on Rocky Linux 9.
- Deploy a Primary DNS server.
- Deploy a Secondary DNS server.
- Configure Forward DNS zones.
- Configure DNS zone transfers between servers.
- Understand and test SOA Serial Number management.
- Configure DNS NOTIFY for automatic zone synchronization.
- Verify DNS resolution and zone synchronization.
- Document configuration steps and troubleshooting procedures.

## Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Rocky Linux 9 |
| DNS Software | BIND |
| DNS Utility Package | bind-utils |
| Virtualization | Oracle VirtualBox |
| Network Type | Host-Only Network |
| Network Address | 192.168.56.0/24 |
| Primary DNS Server | NS1 |
| Secondary DNS Server | NS2 |
| DNS Domain | mcloud.local |

## Network Architecture

The lab consists of two Rocky Linux virtual machines operating on the same Host-Only network.

| Hostname | Role | IP Address |
|---|---|---|
| ns1.mcloud.local | Primary DNS Server | 192.168.56.110 |
| ns2.mcloud.local | Secondary DNS Server | 192.168.56.111 |

### DNS Infrastructure

```text
                  Host-Only Network
                   192.168.56.0/24
                          |
              +-----------+-----------+
              |                       |
       +------+-------+        +------+-------+
       |     NS1      |        |     NS2      |
       |   Primary    |        |  Secondary   |
       |              |        |              |
       | 192.168.56.110|        | 192.168.56.111|
       |              |        |              |
       | BIND / named |        | BIND / named |
       +------+-------+        +------+-------+
              |                       ^
              |                       |
              +---- Zone Transfer ----+
                   DNS NOTIFY
```

## Planned DNS Records

The following DNS records are configured or planned for the `mcloud.local` zone.

| Hostname | Record Type | IP Address |
|---|---|---|
| ns1.mcloud.local | A | 192.168.56.110 |
| ns2.mcloud.local | A | 192.168.56.111 |

Additional host records can be added as the lab progresses.

## Project Structure

The project documentation is organized around the following areas:

```text
linux-dns-server/
│
├── README.md
│
├── configs/
│   ├── named.conf
│   ├── db.mcloud.local
│   └── db.192.168.56
│
├── screenshots/
│   ├── primary-dns/
│   ├── secondary-dns/
│   └── testing/
│
└── docs/
    ├── installation.md
    ├── configuration.md
    ├── testing.md
    └── troubleshooting.md
```

*Note: This is the planned documentation structure. Configuration files and screenshots will be added as the project progresses.*

## Project Status

| Task | Status |
|---|---|
| Rocky Linux 9 installation on both servers | Completed |
| BIND installation on NS1 | Completed |
| BIND installation on NS2 | Completed |
| Primary DNS configuration | Completed |
| Secondary DNS configuration | Completed |
| Forward DNS zone configuration | Completed |
| Zone transfer configuration | Completed |
| DNS NOTIFY configuration | Configured |
| SOA Serial Number update testing | Completed |
| Automatic zone synchronization testing | Completed |
| Reverse DNS configuration and testing | Pending |
| TSIG-secured zone transfers | Pending |
| Final documentation and screenshots | In Progress |

## Primary DNS Server – NS1

The Primary DNS server is responsible for maintaining the original DNS zone data.

**Server details:**

- Hostname: `ns1.mcloud.local`
- IP Address: `192.168.56.110`
- Operating System: Rocky Linux 9
- BIND Service: `named`
- DNS Zone: `mcloud.local`

### Primary DNS Configuration

The main BIND configuration file is:

```bash
/etc/named.conf
```

The Primary DNS zone declaration:

```conf
zone "mcloud.local" IN {
    type master;
    file "/var/named/zones/db.mcloud.local";
    allow-transfer { 192.168.56.111; };
    also-notify { 192.168.56.111; };
};
```

The configuration allows the Secondary DNS server to request zone transfers and receives notifications when the zone is updated.

### Forward Zone File

Zone file location:

```bash
/var/named/zones/db.mcloud.local
```

Example zone records:

```dns
$TTL 3H
@ IN SOA ns1.mcloud.local. support.mcloud.local. (
    2026121702 ; Serial
    1D         ; Refresh
    1H         ; Retry
    1W         ; Expire
    3H         ; Minimum
)

@   IN NS ns1.mcloud.local.
@   IN NS ns2.mcloud.local.

ns1 IN A 192.168.56.110
ns2 IN A 192.168.56.111
```

*Important: The Serial Number above is an example. The actual zone file must use the current serial number configured on NS1.*

## Secondary DNS Server – NS2

The Secondary DNS server maintains a replicated copy of the Primary DNS zone.

**Server details:**

- Hostname: `ns2.mcloud.local`
- IP Address: `192.168.56.111`
- Operating System: Rocky Linux 9
- BIND Service: `named`
- DNS Zone: `mcloud.local`

### Secondary DNS Configuration

The Secondary DNS zone declaration:

```conf
zone "mcloud.local" IN {
    type secondary;
    primaries { 192.168.56.110; };
    file "slaves/db.mcloud.local";
};
```

The Secondary server obtains its zone data from NS1 through DNS zone transfers.

Unlike the Primary server, the Secondary server does not require manual editing of the replicated zone file.

## DNS Zone Transfer and Synchronization

DNS zone transfers allow the Secondary DNS server to receive DNS records from the Primary server.

Two common transfer mechanisms are:

- **AXFR:** Transfers the complete DNS zone.
- **IXFR:** Transfers only the changes when supported and available.

### DNS NOTIFY

DNS NOTIFY allows the Primary DNS server to notify the Secondary server when zone data changes.

This helps the Secondary server detect updates without waiting for the regular refresh interval.

### SOA Serial Number

The SOA Serial Number identifies the version of a DNS zone.

Whenever DNS records are modified on the Primary server, the Serial Number must be increased.

The Secondary server compares the serial number and determines whether it needs to transfer an updated version of the zone.

## Practical Zone Synchronization Test

A practical synchronization test was performed to verify communication between NS1 and NS2.

### Test Procedure

1. Modify an existing DNS record on NS1.
2. Increase the SOA Serial Number.
3. Validate the zone file.
4. Reload the BIND service.
5. Check the zone status on NS2.
6. Query the updated DNS record directly from NS2.

### Configuration Validation

```bash
named-checkconf
```

Validate the forward zone:

```bash
named-checkzone mcloud.local /var/named/zones/db.mcloud.local
```

Reload BIND:

```bash
rndc reload
```

### Check Zone Status on NS2

```bash
rndc zonestatus mcloud.local
```

### Query the Secondary DNS Server

```bash
dig @192.168.56.111 ftp.mcloud.local A +norecurse
```

### Test Result

The FTP DNS record was modified on the Primary DNS server, and the SOA Serial Number was increased.

The updated record was successfully received by the Secondary DNS server without manually modifying its zone file.

**Result:** Automatic Primary-to-Secondary DNS zone synchronization was successfully tested.

## DNS Testing and Validation

The following commands are used to verify DNS service availability and zone functionality.

### Check BIND Service

```bash
systemctl status named
```

### Check DNS Listening Ports

```bash
ss -tulnp | grep :53
```

### Test DNS Resolution on NS1

```bash
dig @192.168.56.110 ns1.mcloud.local A
```

### Test DNS Resolution on NS2

```bash
dig @192.168.56.111 ns2.mcloud.local A
```

### Check SOA Record

```bash
dig @192.168.56.110 mcloud.local SOA
```

### Check DNS Response

```bash
dig @192.168.56.111 ftp.mcloud.local A
```

## Troubleshooting

The following tools and commands are useful for diagnosing BIND and DNS problems.

### Check BIND Configuration

```bash
named-checkconf
```

### Validate DNS Zone Files

```bash
named-checkzone mcloud.local /var/named/zones/db.mcloud.local
```

### Check BIND Logs

```bash
journalctl -u named -n 50 --no-pager
```

### Monitor DNS Traffic

```bash
tcpdump -ni any port 53
```

### Check DNS Service Status

```bash
system
