# BIND DNS Server Installation

## 1. Overview

This document describes the installation of BIND DNS Server on Rocky Linux 9 for the Primary and Secondary DNS infrastructure.

The lab uses two Rocky Linux virtual machines running on Oracle VirtualBox.

## 2. Lab Servers

| Server | Role | IP Address |
|---|---|---|
| NS1 | Primary DNS | 192.168.56.110 |
| NS2 | Secondary DNS | 192.168.56.111 |

Network: `192.168.56.0/24`

DNS Domain: `mcloud.local`

## 3. Operating System

- Operating System: Rocky Linux 9
- DNS Service: BIND
- Service Name: `named`
- Virtualization: Oracle VirtualBox

## 4. Install BIND Packages

Run the following commands on both DNS servers:

```bash
sudo dnf install bind bind-utils -y
```

The packages provide:

- `bind`: BIND DNS server.
- `bind-utils`: DNS troubleshooting and testing utilities such as `dig` and `nslookup`.

## 5. Enable and Start BIND

Enable the service at system startup:

```bash
sudo systemctl enable named
```

Start the service:

```bash
sudo systemctl start named
```

Check the service status:

```bash
sudo systemctl status named
```

## 6. Verify Installation

Check the installed BIND version:

```bash
named -v
```

Check DNS listening ports:

```bash
sudo ss -tulnp | grep ':53'
```

DNS normally uses both UDP and TCP port 53.

## 7. Configuration Files

The main BIND configuration file is:

```text
/etc/named.conf
```

DNS zone files are stored under:

```text
/var/named/
```

The lab uses a dedicated directory for Primary DNS zone files:

```text
/var/named/zones/
```

## 8. Next Steps

After installation, the following configuration tasks are performed:

1. Configure NS1 as the Primary DNS server.
2. Create the Forward DNS zone.
3. Configure NS2 as the Secondary DNS server.
4. Configure DNS zone transfers.
5. Test DNS resolution and synchronization.

## 9. Validation

The installation is considered successful when:

- BIND is installed on both servers.
- The `named` service starts successfully.
- The DNS service listens on port 53.
- DNS utility commands are available.
