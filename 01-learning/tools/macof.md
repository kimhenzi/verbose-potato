# MAC Overflow

floods the local network with random MAC addresses--causing some switches to fail open in repeating mode, facilitating sniffing

## Options
- `-i *interface`: Specify the interface to send on.
- `-s *src*` / `-d *dst*`: Specify source/destination IP address.
- `-e *tha*`: Specify target hardware address.
- `-x *sport*`: Specify TCP **s**ource port.
- `-y *dport*`: Specify TCP **d**estination port.
- `-n *times*`: Specify the number of packets to send.

Values for any options left unspecified will be generated randomly.

(Sources: Ubuntu Manpage)

One of the standard tools used to run **MAC flooding attack** (the local network with random MAC addresses, causing some switchees to fail open in repeating mode, facilitate **sniffing**)
- **Network sniffing:** an adversary places an interface into a position to passibely collect credentials and other data crossing the wire

## MAC Flooding Attack
- Overwhelms a switch's address table with fake MAC entries, causing frames to be sent to all forwarding ports in the relevant VLAN.
- The attack exhausts a finite content addressable memory (CAM) table, usually with the `macof` tool, until the switch fails open.
- MAC flooding differs from MAC spoofing. Flooding breaks switch memory, while spoofing impersonates one address to evade filtering.

A MAC flooding attack deliberately exhausts a switch's MAC address table by sending frames with numerous spoofed source MAC addresses. 
Once the table is full, the switch may be unable to learn legitimate MAC addresses.
Frames destined for MAC addresses that are not in the table are then treated as unknown unicast traffic and flooded to all forwarding ports in the relevant VLAN.

(Sources: Secure W2)
