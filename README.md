# Linux DNS Server – Primary & Secondary DNS Configuration

A practical DNS infrastructure project built with **BIND on Rocky Linux 9**, implementing Primary and Secondary authoritative DNS servers for the `mcloud.local` domain.

The project demonstrates DNS server installation, Forward Zone configuration, Primary/Secondary architecture, zone synchronization, and DNS validation.

## Project Overview

This lab contains two authoritative DNS servers:

- **NS1:** Primary DNS server
- **NS2:** Secondary DNS server

Both servers provide authoritative DNS responses for the `mcloud.local` domain.

## Lab Environment

| Component | Primary DNS (NS1) | Secondary DNS (NS2) |
|---|---|---|
| Operating System | Rocky Linux 9 | Rocky Linux 9 |
| DNS Software | BIND | BIND |
| Server Role | Primary | Secondary |
| IP Address | `192.168.56.110` | `192.168.56.111` |
| DNS Port | 53 | 53 |

**Domain:** `mcloud.local`  
**Network:** `192.168.56.0/24`  
**Virtualization:** VirtualBox

## Network Architecture

```text
                 DNS Clients
                      |
               192.168.56.0/24
                      |
          +-----------+-----------+
          |                       |
          v                       v
   +-------------+         +-------------+
   |    NS1      |         |     NS2     |
   |   Primary   |         |  Secondary  |
   |             |         |             |
   | 192.168.56.110       | 192.168.56.111
   +-------------+         +-------------+
          |                       ^
          |                       |
          +---- Zone Transfer ----+
```

## DNS Records

The Forward DNS zone contains the following records:

| Hostname | Record Type | IP Address |
|---|---|---|
| `ns1.mcloud.local` | A | `192.168.56.110` |
| `ns2.mcloud.local` | A | `192.168.56.111` |
| `www.mcloud.local` | A | `192.168.56.168` |
| `ftp.mcloud.local` | A | `192.168.56.200` |

## Project Structure

```text
.
├── configs/
│   ├── primary/
│   │   ├── named.conf
│   │   ├── db.mcloud.local
│   │   └── README.md
│   │
│   └── secondary/
│       ├── named.conf
│       └── README.md
│
├── docs/
│   ├── installation.md
│   ├── primary-validation.md
│   └── secondary-validation.md
│
├── screenshots/
│   ├── primary/
│   ├── secondary/
│   └── testing/
│
└── README.md
```

## Implementation Details

### Primary DNS (NS1)

- BIND installation and configuration
- Primary Forward Zone creation
- DNS record management
- Zone transfer permission for NS2
- DNS service validation

Configuration files:

- `configs/primary/named.conf`
- `configs/primary/db.mcloud.local`

### Secondary DNS (NS2)

- Secondary DNS configuration
- Zone data synchronization from NS1
- Authoritative DNS response validation
- Zone status verification

Configuration file:

- `configs/secondary/named.conf`

## Validation and Testing

The following commands were used to validate the DNS infrastructure.

**BIND configuration validation:**

```bash
named-checkconf
```

**Forward Zone validation:**

```bash
named-checkzone mcloud.local /var/named/zones/db.mcloud.local
```

**Primary DNS status:**

```bash
rndc zonestatus mcloud.local
```

**Secondary DNS status:**

```bash
rndc zonestatus mcloud.local
```

**DNS resolution through NS1:**

```bash
dig @192.168.56.110 www.mcloud.local A +norecurse
```

**DNS resolution through NS2:**

```bash
dig @192.168.56.111 www.mcloud.local A +norecurse
```

### Verified Results

| Validation | NS1 | NS2 |
|---|---|---|
| Zone loaded | Passed | Passed |
| Zone role | Primary | Secondary |
| Zone serial | `2026121703` | `2026121703` |
| DNS response | `NOERROR` | `NOERROR` |
| Authoritative response | `aa` | `aa` |
| `www` resolution | `192.168.56.168` | `192.168.56.168` |

Both servers successfully returned authoritative responses for `www.mcloud.local`.

## Screenshots

Validation screenshots are organized by server and test category.

### Primary DNS

- `screenshots/primary/primary-zone-validation.png`
- `screenshots/primary/primary-zone-status.png`
- `screenshots/primary/primary-dns-resolution.png`

### Secondary DNS

Secondary validation screenshots can be added to:

- `screenshots/secondary/`

### Testing

Additional test evidence can be added to:

- `screenshots/testing/`

## Documentation

| Document | Description |
|---|---|
| [Installation Guide](docs/installation.md) | BIND installation and initial configuration |
| [Primary Validation](docs/primary-validation.md) | NS1 validation results |
| [Secondary Validation](docs/secondary-validation.md) | NS2 validation results |

## Skills Demonstrated

- Linux System Administration
- Rocky Linux 9
- BIND DNS Server
- Primary and Secondary DNS
- Forward DNS Zone Management
- DNS Resource Records
- DNS Zone Transfer Configuration
- DNS Troubleshooting
- Linux Service Management
- Network Fundamentals

## Project Scope

This project focuses on **Forward DNS** using BIND in an isolated lab environment.

The `.local` domain is used for laboratory purposes. It is reserved for Multicast DNS and is not recommended for production DNS naming.

## Future Improvements

- Secure DNS Zone Transfers using TSIG
- Automated DNS validation
- Monitoring and logging
- Additional DNS troubleshooting scenarios

## Author

Linux System Administration and Network Infrastructure Lab
