---
layout: default
title: Lab 10 - Implement Basic Connectivity
---

# Lab 10: Implement Basic Connectivity — Packet Tracer Walkthrough

**Course:** Calbright College – IT533, Module 12
**Result:** Completed 100% — Check Results score 88/88, all 22 assessment items correct

## Objective

The goal of this lab was to connect two switches and two PCs, apply a basic secure configuration to each switch, assign management IP addresses to the switches, and verify end-to-end connectivity. The lab showed the difference between a switch that forwards traffic and a switch that can be managed over the network.

| Device | Interface | IP Address | Subnet Mask |
| --- | --- | --- | --- |
| S1 | VLAN 1 | 192.168.1.253 | 255.255.255.0 |
| S2 | VLAN 1 | 192.168.1.254 | 255.255.255.0 |
| PC1 | NIC | 192.168.1.1 | 255.255.255.0 |
| PC2 | NIC | 192.168.1.2 | 255.255.255.0 |

## Part 1: Basic Configuration on S1 and S2

The same commands were entered on both switches, with only the hostname different:

```
enable
configure terminal
hostname S1
enable secret class
line console 0
password cisco
login
exit
banner motd #Authorized access only. Violators will be prosecuted to the full extent of the law.#
end
copy running-config startup-config
```

I verified the passwords by logging out with `exit` and logging back in. The console asked for the console password (cisco), and typing `enable` asked for the enable secret (class). The banner appeared at login on both switches.

## Part 2: Configure the PCs and Test

PC1 was set to 192.168.1.1 and PC2 to 192.168.1.2. I then pinged S1 (192.168.1.253) from PC1 — and the ping **failed**. Every request timed out, because the switch's VLAN 1 interface had no IP address yet: no device owned 192.168.1.253, so nothing could reply. The PCs were configured correctly; the missing piece was the switch management interface, which is configured in Part 3.

## Part 3: Configure the Switch Management Interface

On S1:

```
configure terminal
interface vlan 1
ip address 192.168.1.253 255.255.255.0
no shutdown
exit
end
copy running-config startup-config
```

On S2, the same commands with `ip address 192.168.1.254 255.255.255.0`.

The configuration was verified with `show ip interface brief`, which showed Vlan1 up/up with 192.168.1.253 on S1 and 192.168.1.254 on S2. Final pings from PC1:

- PC1 to S1 (192.168.1.253): replies received, 3 of 4 — the first packet timed out while ARP learned the address
- PC1 to S2 (192.168.1.254): replies received, 3 of 4 — same ARP reason
- PC1 to PC2 (192.168.1.2): 4 of 4 replies, 0% loss

## Troubleshooting Steps

1. **Ping from PC1 to S1 failed in Part 2:** All requests timed out. The PCs were configured correctly, but the switch's VLAN 1 interface had no IP address, so no device owned 192.168.1.253. I configured the VLAN 1 interface with an IP address and `no shutdown` in Part 3, then pinged again successfully.
2. **Duplicate IP address on S1:** I first gave S1 the address 192.168.1.1 by mistake, which is PC1's address. The switch displayed `%IP-4-DUPADDR: Duplicate address 192.168.1.1 on Vlan1`, which pointed straight at the wrong value. Re-entering the correct address, 192.168.1.253, replaced the wrong one and cleared the conflict.
3. **First ping packet timed out in the final test:** The first reply of each ping to a new address was lost. No fix was needed — the first packet is used for ARP to learn the MAC address, and the remaining packets succeeded.

## Reflection

This lab showed the difference between a device forwarding traffic and a device being manageable. The switches passed traffic between the PCs before they had any IP address, but they could not be reached until the VLAN 1 interface was addressed and switched on with `no shutdown`. Switches work without configuration, but a management address is what allows administrators to reach them with Telnet or SSH and monitor them instead of relying on a direct console cable.

The most challenging part was entering the wrong address on S1, which duplicated PC1's address. It also showed how the switch itself reports configuration mistakes: the duplicate-address message pointed straight at the wrong value, so I could fix it quickly. I also saw the value of verifying each step, by logging out and back in to test both passwords, and by using `show ip interface brief` and ping to confirm the result. In real networks, a duplicate address or an interface left shut down can cut off access to a device, so careful addressing and verification save time.
