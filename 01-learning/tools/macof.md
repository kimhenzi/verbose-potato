A tool from the `dsniff` package (a set of password sniffing and network traffic analysis tools written by security researcher and startup founder Dug Song to parse different application protocols and extract relevant information)

# MAC Overflow

Floods the local network with random MAC addresses--causing some switches to fail-open in repeating mode, facilitating sniffing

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

## Output from the `macof` program

Macof generates between between 10,000 and 15,000 packets per second. Each packet is sent with random source and destination IP address. Also source and destination MAC address is different for each Ethernet frame

### Leading `0.0.0.0`
All the attacker needs to do is poison switch with many **fake MAC addresses** that fills up entire MAC address table. Switch learns these fake MAC addresses and fake frames are also flooded to all switch ports in particular VLAN.

(Sources: brezular.com)