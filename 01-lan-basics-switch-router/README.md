# Lab 01 — Basic LAN, Switch & Router CLI

Basic single-LAN Packet Tracer lab verifying manual cabling, baseline Cisco IOS configuration, switch SVI management, and ICMP connectivity.

## Topology
![Lab 01 Topology](topology.png)

## IP Addressing (`192.168.10.0/24`)
| Device | Model | Interface | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| R1 | ISR 4331 | GigabitEthernet0/0/0 | 192.168.10.1 | 255.255.255.0 | — |
| SW1 | Catalyst 2960-24TT | Vlan1 (SVI) | 192.168.10.2 | 255.255.255.0 | 192.168.10.1 |
| PC1 | PC-PT | FastEthernet0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC2 | PC-PT | FastEthernet0 | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 |

## Cabling (Copper Straight-Through, Manual)
- `R1 Gig0/0/0` ↔ `SW1 Gig0/1`
- `SW1 Fa0/1` ↔ `PC1 Fa0`
- `SW1 Fa0/2` ↔ `PC2 Fa0`

## Key Concepts Applied
- Baseline CLI setup (`hostname`, `banner motd`, port `description`, `copy running-config startup-config`)
- Layer 2 switch management via `Vlan1` SVI + `ip default-gateway`
- Static IPv4 addressing and end-to-end ICMP verification

## Verification Screenshots
### Ping Test
![Ping Test](screenshots/01-lan-basics-switch-routerscreenshotsping-test.png)

### R1 Configuration
![R1 Configuration](screenshots/01-lan-basics-switch-routerscreenshotsR1.png)


## Lab Files
- Packet Tracer topology: [`01-lan-basics-switch-router.pkt`](01-lan-basics-switch-router.pkt)
- Exported router config: [`configs/R1.txt`](configs/R1.txt)
- Exported switch config: [`configs/SW1.txt`](configs/SW1.txt)
