# 🌐 Enterprise Routing Implementation
### Configuring Inter-LAN Communication over a WAN Serial Link

![Cisco IOS](https://img.shields.io/badge/Cisco-IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![RIPv2](https://img.shields.io/badge/Protocol-RIPv2-green?style=for-the-badge)
![Static Routing](https://img.shields.io/badge/Routing-Static%20%26%20Dynamic-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
[![GitHub](https://img.shields.io/badge/GitHub-ak8x6-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ak8x6)

---

## 💡 What This Is

A hands-on network engineering implementation where I designed, cabled, and configured a multi-router environment from scratch — enabling two isolated LANs to communicate across a WAN serial link.

This covers the core routing workflow that network engineers deal with in real infrastructure: assigning IPs, bringing up interfaces, choosing a routing strategy, verifying reachability end-to-end, and knowing *when and why* to switch approaches.

---

## 🏗️ What Was Built

```
  [PC1] ── [Switch S1] ── [R1] ══Serial WAN══ [R2] ── [Switch] ── [PC2]

  LAN A: 192.168.10.0/24        WAN: 192.168.20.0/24        LAN B: 192.168.30.0/24
```

| Device | Interface | IP Address |
|--------|-----------|------------|
| R1 | GigabitEthernet0/1 | 192.168.10.1 |
| R1 | Serial0/0/1 (DCE) | 192.168.20.1 |
| R2 | Serial0/0/1 (DTE) | 192.168.20.2 |
| R2 | GigabitEthernet0/1 | 192.168.30.1 |
| PC1 | NIC | 192.168.10.3 |
| PC2 | NIC | 192.168.30.3 |

---

## ⚙️ Technical Decisions Made

### 1. Serial DCE/DTE Role Identification
Before touching any configuration, I ran `show controllers s0/0/1` to identify which router owned the DCE end of the serial cable. The DCE side is responsible for clock synchronization on the WAN link — getting this wrong breaks the connection at Layer 1. R1 was confirmed DCE, so `clock rate` was already active.

### 2. Static Routing — Implemented First, Then Removed
I deliberately configured a static route first:
```ios
ip route 192.168.30.0 255.255.255.0 192.168.20.2
```
This got PC1 → PC2 communication working. However, static routes require manual upkeep on every router and have zero failover capability — not scalable. I removed it to implement a better solution.

### 3. RIPv2 — The Right Trade-off for This Topology
After removing the static route, I configured RIPv2 with `no auto-summary` on both routers. The key details:

```ios
router rip
 version 2
 no auto-summary
 network 192.168.10.0
 network 192.168.20.0
```

RIPv2 over RIPv1 because: it supports classless routing (VLSM), sends subnet masks in updates, and supports MD5 authentication. `no auto-summary` prevents it from collapsing subnets at classful boundaries — critical when your networks span discontiguous address spaces.

The remote network appeared in R1's routing table as:
```
R    192.168.30.0/24 [120/1] via 192.168.20.2
```
Administrative distance 120, 1 hop — route successfully learned dynamically.

### 4. Out-of-Band Console Management
All router configuration was done via console cable (PuTTY, 9600 baud) — not over the network. This is the correct approach in real deployments: you don't rely on the network being up to configure the network.

---

## ✅ Outcomes

| Test | Result |
|------|--------|
| R1 interface GigabitEthernet0/1 | ✅ Up/Up |
| R1 interface Serial0/0/1 | ✅ Up/Up |
| PC1 → R1 (gateway) ping | ✅ Reachable |
| PC1 → R2 serial IP ping (static route) | ✅ Reachable |
| PC1 → PC2 ping (static route) | ✅ Reachable |
| PC1 → PC2 ping after removing static route | ❌ Unreachable (expected) |
| PC1 → PC2 ping after RIPv2 converged | ✅ Reachable |

---

## 📂 Repository Structure

```
Enterprise-Routing-Implementation/
│
├── README.md                                      ← Project overview (here)
├── Enterprise-Routing-Implementation.pdf          ← Full technical documentation & screenshots
├── LAB-NOTES.md                                   ← IOS command reference & troubleshooting checklist
├── configs/
│   ├── R1-running-config.txt                      ← R1 complete IOS configuration
│   └── R2-running-config.txt                      ← R2 complete IOS configuration
└── topology/
    └── network-diagram.png                        ← Network topology diagram
```

> 📄 **The full step-by-step implementation, CLI output screenshots, and verification results are in the [PDF documentation](./Enterprise-Routing-Implementation.pdf).**

---

## 🧰 Tools & Technologies

| Tool | Usage |
|------|-------|
| **Cisco IOS CLI** | Router configuration, verification commands |
| **Cisco 1941 Router** | Enterprise-grade routing hardware |
| **Cisco Catalyst 2960 Switch** | Layer 2 LAN switching |
| **PuTTY** | Console (out-of-band) access via serial |
| **Cisco Packet Tracer** | Topology simulation & testing |
| **Windows CMD** | `ipconfig`, `ping`, end-host verification |

---

## 🔧 Skills Applied

- IPv4 addressing and subnetting across multiple network segments
- WAN serial link setup — DCE/DTE identification and clock synchronization
- Cisco IOS interface configuration and management
- Static route implementation and removal
- RIPv2 dynamic routing with VLSM support (`no auto-summary`)
- Routing table interpretation (`C`, `S`, `R` route types)
- Systematic network troubleshooting from Layer 1 up

---

## 📚 References

- [Cisco IOS IP Routing: RIP Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_rip/configuration/xe-16/irr-xe-16-book.html)
- [Cisco 1941 ISR Product Page](https://www.cisco.com/c/en/us/products/routers/1941-integrated-services-router-isr/index.html)

---

## 👤 Author

**Ahmad Kassem**
- GitHub: [@ak8x6](https://github.com/ak8x6)
- Repository: [Enterprise-Routing-Implementation](https://github.com/ak8x6/Enterprise-Routing-Implementation)
