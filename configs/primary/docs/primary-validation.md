# Primary DNS Server – Validation and Testing

## 1. Test Environment

| Parameter | Value |
|---|---|
| Server | NS1 |
| Role | Primary DNS |
| Operating System | Rocky Linux 9 |
| BIND Version | 9.16.50 |
| DNS Server IP | 192.168.56.110 |
| DNS Zone | mcloud.local |

## 2. BIND Configuration Validation

Command:

```bash
named-checkconf
```

Result:

The command completed without displaying any errors.

**Status: PASS**

## 3. Forward Zone Validation

Command:

```bash
named-checkzone mcloud.local /var/named/zones/db.mcloud.local
```

Result:

```text
zone mcloud.local/IN: loaded serial 2026121703
OK
```

The Forward DNS zone was loaded successfully.

**Status: PASS**

## 4. Primary Zone Status

Command:

```bash
rndc zonestatus mcloud.local
```

Verified results:

```text
name: mcloud.local
type: primary
files: /var/named/zones/db.mcloud.local
serial: 2026121703
nodes: 5
secure: no
dynamic: no
```

The zone is loaded as a Primary DNS zone.

**Status: PASS**

## 5. DNS Resolution Test

Command:

```bash
dig @192.168.56.110 www.mcloud.local A +norecurse
```

Relevant response:

```text
status: NOERROR
flags: qr aa

QUESTION SECTION:
www.mcloud.local. IN A

ANSWER SECTION:
www.mcloud.local. 10800 IN A 192.168.56.168
```

The DNS server returned the expected IPv4 address.

The `aa` flag indicates that the response is authoritative.

**Status: PASS**

## 6. Test Summary

| Test | Result |
|---|---|
| BIND configuration syntax | PASS |
| Forward zone validation | PASS |
| Primary zone status | PASS |
| Authoritative DNS response | PASS |

## 7. Notes

The DNS zone uses the `mcloud.local` domain for this isolated lab environment.

The `.local` suffix is reserved for Multicast DNS (mDNS) and may cause resolver conflicts on some client systems.

All tests in this document were performed directly against the Primary DNS server.
