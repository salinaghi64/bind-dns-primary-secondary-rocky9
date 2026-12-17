# Secondary DNS Validation

## 1. Zone Status Validation

Command:

```bash
rndc zonestatus mcloud.local
```

Observed output:

```text
name: mcloud.local
type: secondary
files: db.mcloud.local
serial: 2026121703
nodes: 5
secure: no
dynamic: no
```

Result: The zone was successfully loaded as a Secondary DNS zone.

## 2. DNS Resolution Test

Command:

```bash
dig @192.168.56.111 www.mcloud.local A +norecurse
```

Observed result:

```text
status: NOERROR
flags: qr aa

www.mcloud.local. 10800 IN A 192.168.56.168
```

Result: NS2 successfully resolved the requested hostname and returned an authoritative response.

## 3. Validation Summary

| Test | Expected Result | Actual Result |
|---|---|---|
| Zone type | Secondary | Passed |
| Zone loading | Successful | Passed |
| Zone serial | 2026121703 | Passed |
| DNS response | NOERROR | Passed |
| Authoritative flag | aa | Passed |
| www A record | 192.168.56.168 | Passed |

## 4. Conclusion

The Secondary DNS server (NS2) successfully loaded the `mcloud.local` zone and provided authoritative DNS responses.

The observed zone serial matches the Primary DNS server, confirming that both servers currently have the same zone version.

The Secondary DNS implementation is operational in the lab environment.
