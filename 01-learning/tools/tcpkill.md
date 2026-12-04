A network utility program that can be used to terminate connections to or from a particular host, network, port, or combination of all.
These programs take standard **Berkeley Packet Filter (BPF)** filters.
This can be used for both **port mirroring** and **ARP spoofing**.

## DoS with tcpkill (within a WAN or LAN)
Can be done by using a sniffer like `dsniff` or `tcpdump` to look at the packets that are being transmitted and to pick a target that you want to deny service.
- E.g. `tcpkill -9 host 192.168.100.38` will kill all outgoing tcp packets between the target and the rest of the network.

### Options
- **`-i`** : Specify which interface you want the program to listen on. The default option interface on most computers is **eth0**, because most computers only have one interface.
- `-1...9` : Specify the degree of brute force you want the attack to use on the target, with `-1` being the least brute and `-9` being the most brute. Computers on network with very fast connection usually require more brute force in order to successfully perform a DoS attack on them.


## BPF (Berkeley Packet Filter) 
A network tap mechanism/packet filter which permits packets to be captured and filtered at the OS level.
It provides a raw interface to data link layers, permitting raw link-layer packets to be sent and received, and allows a userspace process to supply a filter program that specifies which packets it wants to receive.
- For example, a **tcpdump** process may want to receive only packets that initiate a TCP connection, BPF returns only packets that pass the filter that the process supplies. This avoids copying unwanted packets from the OS kernel to the process, greatly improving performance.

BPF is used by programs that need to, among other things, analyse network traffic. If the driver for the network interface supports **promiscuous mode**, it allows the interface to be put into that mode so that all packets on the network can be received, even those destined to other hosts.

### **Promiscuous mode:** 
a mode for a **wired network interface controller (NIC)** or wireless network interface controller (WNIC) that causes the controller to pass all traffic it receives to the **central processing unit (CPU)** rather than passing only the frames that the controller is specifically programmed to receive.

This mode is normally used for packet sniffing that takes place on a router or on a computer connected to a wired network or one being part of a wireless LAN.

Interfaces are placed into promiscuous mode by **software bridges** often used with **hardware virtualisation**.

In IEEE 802 networks such as Ethernet or IEEE 802.11, each frame includes a destination MAC address.
- In non-promiscuous mode, when a NIC receives a frame, it drops it unless the frame is addressed to that NIC's MAC address or is a broadcast or multicast addressed frame. 
- In promiscuous mode, however, the NIC allows all frames through, thus allowing the computer to read frames intended for other machines or network devices.

Promiscuous mode is often used to diagnose network connectivity issues. Some protocols like **FTP** and **Telnet** transfer data and passwords in clear text, without encryption, and network scanners can see this data.

As promiscuous mode can be used in a malicious way to capture private data in transit on a network, computer security professionals might be interested in detecting network devices that are in promiscuous mode.
- In promiscuous mode, some software might send responses to frames even though they were addressed to another machine.
- However, experienced sniffers can prevent this (e.g., using carefully designed **firewall** settings).
  - An example is sending a **ping** with the wrong MAC address but the right IP address.
  - If an adapter is operating in **normal mode**, it will drop this frame, and the IP stack never sees or responds to it.
  - If the adapter is in **promiscuous mode**, the frame will be passed on, and the IP stack on the machine (to which a MAC address has no meaning) will respond as it would to any other ping. The sniffer can prevent this by configuring a **firewall** to block ICMP traffic.

#### **Network bridge:** 
a computer networking device that create a single, aggregate network from multiple communication networks or network segments

  - Distinct from routing, which allows multiple networks to communicate independently and yet remain separate, whereas bridging connects two separate networks as if they were a single network.
  - In the OSI model, bridging is performed in the data link layer (layer 2).
  - If one or more segments of the bridged network are wireless, the device is known as a wireless bridge.


## Port mirroring
Used on a network **switch** to send a copy of network packets seen on one switch port (or an entire VLAN) to a network monitoring connection on another switch port. 

This is commonly used for network appliances that require monitoring of network traffic such as an **IDS (intrusion detection system)**, passive probe or real user monitoring (RUM) technology that is used to support application performance management (APM).

Network engineers or administrators use port mirroring to analyse and debug data or diagnose errors on a network.


## ARP spoofing
A technique by which an attacker sends (spoofed) ARP messages onto a LAN.
Generally, the aim is to associate the attacker's MAC address with the IP address of another host, such as the default gateway, causing any traffic meant for that IP address to be sent to the attacker instead.

May allow an attacker to intercept data frames on a network, modify the traffic, or stop all traffic.
Often the attack is used as an opening for other attacks, such as DoS, MiTM, or session hijacking attacks.
The attacker may choose to inspect the packets (spying), while forwarding the traffic to the actual default destination to avoid discovery, modify the data before forwarding it (MitM), or launch a DoS attack by causing some or all of the packets on the network to be dropped.

The attack can only be used on networks that use ARP, and requires the attacker to have direct access to the local network segment to be attacked.

### ARP vulnerabilities
ARP is a stateless protocol.
Network hosts will automatically cache any ARP replies they receive, regardless of which or any network hosts requested them.
Even ARP entries that have not yet expired in the cache will be overwritten when a new ARP reply packet is received.

There is no method in the ARP protocol by which a host can authenticate the peer from which the packet originated.
This behaviour is the vulnerability that allows **ARP spoofing** to occur.

### Defences

#### Static ARP entries
The simplest form of certification: the use of static, read-only entries for critical services in the ARP cache of a host.
While static entries provide some security against spoofing, they increase maintenance effort as address mappings for all systems in the network must be generated and distributed.

#### Detection and prevention software
Generally relies on some form or certification or cross-checking of ARP responses.
Uncertified ARP responses are then blocked.
These techniques may be integreted with the **DHCP** server so that both dynamic and static IP addresses are certified.

The existence of multiple IP addresses associated with a single MAC address may indicate an ARP spoof attack, although there are legitimate uses of such a configuration.
In a more passive approach, a device listens for ARP replies on a network and sends a notification via email when an ARP entry changes.

(Sources: Wikipedia)