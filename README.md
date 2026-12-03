# Home Network Security Lab

## Project Overview

My goal is to build a production quality home cybersecurity lab using OPNsense, VLAN segmentation, IDS/IPS, centralized logging, and VPN services while documenting the entire deployment for educational and professional purposes.

I started this project as a Computer Science student with a focus in Cybersecurity. I wanted to get some hands-on experience with networking and understand how the devices in my own house work together. Since my household uses the network for gaming, streaming, and everyday use, I also wanted to make sure that the firewall would not become a bottleneck for my 940 Mbps fiber connection.

**Current status:** The firewall and managed switch are installed and running on my home network. The ISP gateway is in transparent bridge mode, and OPNsense is now the internet-facing router and firewall. Internal VLANs and additional security features have not been configured yet.

## Hardware

| Device | Purpose |
| --- | --- |
| Adtran C424G | Existing Quantum Fiber gateway, now in transparent bridge mode |
| Intel N150 fanless mini PC | Dedicated OPNsense router and firewall |
| TP-Link Omada ES210X-M2 | Managed switch with eight 2.5 GbE Ethernet ports and two 10 Gb SFP+ slots |
| Araknis AN-ACC-INJ-POE-30W | Provides power and data to the existing wireless access point |
| Existing wireless access point | Provides Wi-Fi to the house |

The N150 has four Intel I226-V 2.5 GbE ports, 16 GB of DDR4 RAM and a 256 GB NVMe SSD. I chose a fanless appliance because all of the networking equipment sits in an On-Q panel in my house and space is limited. I also went with a 2.5 GbE switch so that I would have room for a faster internet connection in the future without having to replace the switch again.

## Network Topology

### Before the project

My existing network used the Adtran C424G and an Araknis AN-110-RT-2L1W router. The Araknis was connected to a five-port AN-110-SW-C-5 switch that provided connectivity to wired devices and the PoE injector for the wireless access point.

I used `ipconfig` on my PC, traceroute, and the Adtran's management interface to identify the two local networks and determine that the Araknis was acting as my PC's default gateway. The Adtran was also operating as a router. Double NAT was suspected, although I did not directly verify the Araknis NAT configuration.

### Current network

```mermaid
flowchart TD
    A[Quantum Fiber] --> B[Adtran C424G - Transparent Bridge, Tagged-201]
    B -->|WAN - ETH1| C[N150 - OPNsense]
    C -->|LAN - ETH0| D[Omada ES210X-M2]
    D --> E[Wired PCs]
    D --> F[Gaming console]
    D --> G[Wired streaming device]
    D --> H[PoE injector]
    H --> I[Wi-Fi access point]
    I -.-> J[Wireless devices]
```

The Adtran handles the fiber connection and the ISP's VLAN 201 tag. OPNsense receives its WAN IPv4 address using DHCP and is responsible for routing and firewalling the home network. The switch connects my wired devices and the wireless access point to the LAN.

| OPNsense port | Interface | Assignment |
| --- | --- | --- |
| ETH0 | igc0 | LAN |
| ETH1 | igc1 | WAN |
| ETH2 | igc2 | Unassigned |
| ETH3 | igc3 | Unassigned |

| Switch port | Connection |
| --- | --- |
| 1 | OPNsense LAN (ETH0) |
| 2 | PoE injector (data input) |
| 3–4 | Wired PCs |
| 5 | Streaming device |
| 6 | Gaming console |
| 7–8 | Available |

## Installation and Configuration

### 1. Installing OPNsense

The N150 arrived with pfSense already installed. I wanted to go through the installation process myself, so I downloaded the official OPNsense 26.7 VGA AMD64 image. The SHA-256 checksum of the downloaded file matched the published checksum. I extracted the image and used Rufus to write it to a 16 GB USB drive.

I connected a monitor and keyboard to the N150 and booted from the USB instead of the internal SSD. I installed OPNsense using ZFS with a single-drive pool, which replaced the existing pfSense installation. After removing the installer USB, I verified that the N150 booted into OPNsense from the SSD.

I also checked the hardware from the console using `sysctl hw.physmem` and `geom disk list`. The system reported about 15.75 GiB of usable RAM and a 238 GiB SSD, consistent with the advertised 16 GB of RAM and 256 GB drive.

### 2. Initial Setup

I connected my PC directly to the N150 while the rest of the house was still using the old network. I verified which physical ports corresponded to the LAN and WAN interfaces, completed the setup wizard, and confirmed that my PC could receive its network settings through DHCP and access the OPNsense dashboard.

| Setting | Initial configuration |
| --- | --- |
| LAN IPv4 | Static, 192.168.1.1/24 |
| LAN DHCP server | Enabled |
| WAN IPv4 | DHCP |
| DNS servers configured on the firewall | Cloudflare (1.1.1.1), Quad9 (9.9.9.9) |
| DNS server override from WAN | Disabled |
| Unbound DNS | Enabled |

I kept the existing LAN subnet so that moving the devices over would be easier. I first connected the WAN to the Adtran while it was still in router mode. This allowed me to test internet access through OPNsense without changing the rest of the household network. The link from the firewall to my PC negotiated at 2.5 Gbps, and the WAN link to the Adtran negotiated at 1 Gbps.

### 3. Replacing the Router and Switch

Once I had working internet on my PC through OPNsense, I replaced the Araknis router and the five-port switch with the N150 and Omada switch. I connected the Adtran to ETH1 on the N150 and ETH0 to port 1 on the Omada switch. The rest of the house was connected through the switch.

Both wired PCs were able to access the internet, but the Wi-Fi network did not appear at first. I looked back at a picture of the old setup and realized that I had swapped the Ethernet cables on the PoE injector. I corrected the connections so that the data input went to the switch and the powered output went to the access point. The Wi-Fi network came back and the internet speed test reached approximately 940 Mbps in both directions.

I also updated OPNsense and saved a configuration backup before changing the ISP gateway's operating mode.

### 4. Reviewing the Firewall

Before putting the Adtran into bridge mode, I reviewed the WAN, LAN and floating firewall rules as well as destination NAT. OPNsense was already using its default stateful firewall configuration, even though I had not created any of my own rules.

- No custom WAN allow rules were defined.
- LAN had the default IPv4 and IPv6 allow rules and automatically generated rules for services such as DHCP and local management.
- No custom floating rules or destination NAT port forwards were present.

I left those rules unchanged. The default WAN policy blocks unsolicited incoming connections unless a rule allows them, while connection tracking allows responses to connections initiated from the LAN.

### 5. Adtran Bridge Mode

I contacted Quantum Fiber to confirm that the C424G supported transparent bridging. They instructed me to change the ISP protocol to **Transparent Bridging** and the transport mode to **Tagged-201**.

After applying those settings, the internet cut out. I went to the interface overview in OPNsense and refreshed the WAN connection. It received a public IPv4 address and the internet came back. I did not have to configure VLAN 201 on OPNsense because the Adtran was handling the ISP tag.

## Performance Testing

| Test | Download | Upload | Latency |
| --- | ---: | ---: | ---: |
| Initial OPNsense test behind Adtran in router mode | 864.4 Mbps | 762.8 Mbps | 12 ms |
| After replacing the router and switch | ~940 Mbps | ~940 Mbps | — |
| After enabling Adtran transparent bridge mode | ~920 Mbps | ~900 Mbps | — |

These are the results from the internet speed tests I performed during the installation. The results are close to my 940 Mbps fiber plan and give me a starting point for comparison when I enable more security features. I have not tested IDS/IPS or other inspection features yet.

## Project Progress

- [x] Document existing network and select hardware
- [x] Install OPNsense and verify the appliance hardware
- [x] Complete initial setup and test WAN/LAN connectivity
- [x] Replace the Araknis router and switch with OPNsense and a managed switch
- [x] Verify wired connectivity and restore Wi-Fi
- [x] Update OPNsense and review default firewall rules
- [x] Enable transparent bridge mode and verify a public WAN IPv4 address
- [x] Record internet speed test results

This is where I am currently at in the project. I still need to set up switch management, design and test internal VLANs, and work on DNS filtering, VPN access, IDS/IPS, and centralized logging. I plan to document those features separately as I actually implement and test them.

Configuration backups, passwords, and the public WAN address are kept private.
