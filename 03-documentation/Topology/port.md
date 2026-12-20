## SPAN (Switch port Analyser)
The SPAN feature, which is sometimes called port mirroring or port monitoring, selects network traffic for analysis by a network analyser. The network analyser can be a Cisco Switch Probe device or other Remote Monitoring (RMON) probe.

### How it works
The SPAN feature was introduced on switches because of a fundamental difference that switches have with hubs. When a hub receives a packet on one port, the hub sends out a copy of that packet on all ports except on the one where the hub received the packet.

After a switch boots, it starts to build up a Layer 2 forwarding table on the basis of the source MAC address of the different packets that the switch receives. After this forwarding table is built, the switch forwards traffic that is destined for a MAC address directly to the corresponding port.

For example, to capture Ethernet traffic that is sent by host A to host B, and both are connected to a hub, just attach a sniffer to this hub. All other ports see the traffic between hosts A and B.
On a switch, after the host B MAC address is learned, unicast traffic from A to B is only forwarded to the B port. Therefore, the sniffer does not see this traffic.
In this configuration, the sniffer only captures traffic that is flooded to all ports, such as:
* Broadcast traffic
* Multicast traffic with CGMP or Internet Group Management Protocol (IGMP) snooping disabled
* Unknown unicast traffic

Unicast flooding occurs when the switch does not have the destination MAC in its **content-addressable memory (CAM) table**. The switch does not know where to send the traffic. The switch floods the packets to all the ports in the destination VLAN. (This is the vulnerability **CAM table overflow attack** utilises)
An extra feature is necessary that artificially copies unicast packets that host A sends to the sniffer port: **SPAN port**
The sniffer is attached to a port that is configured to receive a copy of every packet that host A sends. This port is called a SPAN port.

### SPAN Terminology
* **Reflector Port** -- A port that copies packet onto an RSPAN VLAN.
* **Source (SPAN) port** -- A port that is monitored with use of the SPAN feature.
* **Local SPAN** -- The SPAN feature is local when the monitored ports are all located on the same swith as the destination port.
* **Remote SPAN (RSPAN)** -- Some source ports are not located on the same switch as the destination port.

(Sources: Cisco/Configuration Example and TechNotes)