# Phase 1 - Lab Base

## Introduction

In this phase I built the base of my lab. The goal was simple: create an isolated network with a firewall, so I can practice attacks and defense safely, without touching my home network.

## Network diagram

```
        Internet
           |
   [ VirtualBox NAT ]
           |
     WAN (le0) - DHCP
   +-------------------+
   |   pfSense 2.7.2   |
   +-------------------+
     LAN (le1) - 192.168.10.1/24
           |
   [ lab-lan (internal network) ]
           |
     Kali Linux - 192.168.10.100 (DHCP)
```

## Virtual machines

| VM | OS | RAM | CPU | Network |
|---|---|---|---|---|
| pfSense | pfSense CE 2.7.2 | 1 GB | 1 | Adapter 1: NAT / Adapter 2: lab-lan |
| Kali | Kali Linux 2026.1 | 3 GB | 2 | Adapter 1: lab-lan |

## Steps

### 1. Install pfSense

I created a VirtualBox VM (FreeBSD 64-bit) with two network adapters and installed pfSense CE 2.7.2 with the offline ISO.

![pfSense console](images/01-pfsense-console.png)

### 2. Configure the LAN

I set the LAN IP to `192.168.10.1/24` and enabled the DHCP server (`192.168.10.100` - `192.168.10.200`).

### 3. Connect Kali Linux

Kali is only in `lab-lan`. It got an IP from the pfSense DHCP server.

![Kali IP address](images/03-kali-ip.png)

### 4. Finish the pfSense setup

I used the web interface from Kali (`https://192.168.10.1`), ran the setup wizard and changed the default admin password.

![pfSense dashboard](images/02-pfsense-dashboard.png)

### 5. Block the lab from my home network

I created a firewall rule on the LAN interface:

- **Action:** Block
- **Protocol:** Any
- **Source:** LAN subnets
- **Destination:** `192.168.110.0/24` (my home network)

![Firewall rules](images/04-firewall-rules.png)

### 6. Test

| Test | Before rule | After rule |
|---|---|---|
| `ping 192.168.110.1` (home network) | Works | Blocked (100% packet loss) |
| `ping 8.8.8.8` (internet) | Works | Works |

![Ping test](images/05-ping-test.png)

## Problems and solutions

| Problem | Solution |
|---|---|
| `CPU doesn't support long mode` | Changed the VM type to 64-bit |
| `requires a local APIC` | Enabled I/O APIC in the VM settings |
| Netgate Installer: `Cannot connect to installer daemon` | Used the offline pfSense CE 2.7.2 ISO |
| Kali did not get an IP | The pfSense VM was off. Now I always start pfSense first |
| Kali was very slow | An old Wazuh installation was using the RAM. I disabled it |

## Conclusion

Now I have an isolated lab network with a working firewall. Kali can use the internet, but it cannot reach my home network. This is the base for the next phase: a small SOC with Wazuh.
