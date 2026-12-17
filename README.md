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
   |     NS1     |         |     NS2     |
   |   Primary   |         |  Secondary  |
   |             |         |             |
   | 192.168.56.110        | 192.168.56.111
   +-------------+         +-------------+
          |                       ^
          |                       |
          +---- Zone Transfer ----+
```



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
│   └── secondary/
│
└── README.md
```
