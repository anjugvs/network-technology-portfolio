# Lab 8: Connect a Router to a LAN — Packet Tracer Walkthrough

**Course:** Calbright College – IT533, Module 11
**Result:** Completed 100% — Check Results score 54/54, all assessment items correct

## Objective

The goal of this lab was to connect two routers to their LANs. First, I gathered information from the routers using show commands. Then I configured the LAN interfaces on both routers with IP addresses and descriptions, saved the configurations, and verified end-to-end connectivity across the network.

The topology has 5 networks in total: 4 LANs and 1 WAN (the serial link between R1 and R2). R1 serves the 192.168.10.0/24 and 192.168.11.0/24 LANs, and R2 serves the 10.1.1.0/24 and 10.1.2.0/24 LANs.

## Part 1: Display Router Information

Before changing anything, I read each router's existing configuration:

- `show interfaces` displays statistics for all interfaces; `show interfaces serial 0/0/0` shows one interface only.
- R1's Serial 0/0/0 already had the WAN address **209.165.200.225/30** with bandwidth **1544 Kbit**.
- R1's GigabitEthernet 0/0 had **no IP address yet** — the output had no "Internet address" line, and the interface was administratively down. Its MAC address is 000d.bd6c.7d01 and its bandwidth is 100000 Kbit. It gets configured in Part 2.
- `show ip interface brief` gives a quick summary of interfaces, statuses, and IP addresses. R1 has 2 serial interfaces and 6 Ethernet interfaces (2 Gigabit at 1000 Mbps and 4 FastEthernet at 100 Mbps); R2 has 2 serial and 2 Ethernet interfaces.
- `show ip route` showed only 1 connected route at the start (209.165.200.224/30, the WAN link). With no default route set, a router drops any packet whose destination network is not in its routing table.

## Part 2: Configure Router Interfaces

On R1:

```
configure terminal
interface gigabitethernet 0/0
description LAN connection to S1
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
interface gigabitethernet 0/1
description LAN connection to S2
ip address 192.168.11.1 255.255.255.0
no shutdown
end
copy running-config startup-config
```

On R2:

```
configure terminal
interface gigabitethernet 0/0
description LAN connected to S3
ip address 10.1.1.1 255.255.255.0
no shutdown
exit
interface gigabitethernet 0/1
description LAN connected to S4
ip address 10.1.2.1 255.255.255.0
no shutdown
end
copy running-config startup-config
```

The configuration on each router was saved to NVRAM with `copy running-config startup-config`.

## Part 3: Verify Connectivity

- After configuration, each router had 3 interfaces up/up with IP addresses (GigabitEthernet0/0, GigabitEthernet0/1, and Serial0/0/0). Interface descriptions do not appear in `show ip interface brief` output — they can be checked with `show interfaces` or `show running-config`.
- Each router's routing table then held 3 connected routes (C) and 2 OSPF routes (O) — each router learned the other router's two LANs through OSPF. 3 + 2 = 5 routes, matching the 4 LANs and 1 WAN in the topology.
- End-to-end pings passed: from R1 to PC1 (192.168.10.10) and from R2 to PC2 (192.168.11.10), each at 80% (4/5) on the first try.

## Troubleshooting Steps

1. **Wrong device window:** Twice, I typed R1's interface block into R2's CLI window by mistake. The second time, it overwrote R2's GigabitEthernet0/0 address with 192.168.10.1 (R1's address), and the completion dropped from 44% to 38%. I fixed it by re-entering R2's correct description and IP address (10.1.1.1) on that interface — the new values overwrite the wrong ones. After that, I closed R2's window and checked the window title (R1 or R2) before typing any commands.
2. **Bad mask errors:** Several ip address commands were rejected with a Bad mask message because I typed the subnet mask as 255.25.255.9 and 255.25.255.0 instead of 255.255.255.0 — one digit group kept losing a 5. I fixed this by typing the mask slowly, one group at a time (255, 255, 255, 0), and checking the line before pressing Enter.
3. **First ping results:** The first ping from R1 to PC1 succeeded at 80% (4 of 5). This is expected — the first packet is lost while the devices learn the path (ARP). The ping from R2 to PC2 also succeeded at 80% on the first try.

## Reflection

In this lab I learned how to configure router interfaces to connect LANs, assign IPv4 addresses and subnet masks, and bring interfaces up with no shutdown. I also learned to check interface status and routing using show interfaces, show ip interface brief, and show ip route.

The most challenging part was keeping track of which router I was typing on. I entered R1's settings into R2's window by mistake, and a typing error in the subnet mask kept producing a Bad mask error. I overcame these problems by slowing down, checking the router name in the prompt before typing, reading each error message carefully, and verifying my work with the show commands and pings until both routers could reach the PCs. This applies to real networks because a configuration entered on the wrong device, or with a wrong mask, can cause an outage.

---
## More from this portfolio

- [Lab 10: Implement Basic Connectivity — Module 12](https://anjugvs.github.io/network-technology-portfolio/lab-10-implement-basic-connectivity.html)

- [Data Analysis](https://anjugvs.github.io/network-technology-portfolio/data-analysis.html)
