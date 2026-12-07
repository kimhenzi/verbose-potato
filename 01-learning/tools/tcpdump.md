A data-network packet analyser computer program that runs under a command line interface.
It allows the user to display TCP/IP and other packets being transmitted or received over a network to which the computer is attached.

Tcpdump works on most Unix-like OS.
In those systems, tcp uses the `libpcap` library to capture packets.

## Common uses
tcpdump prints the contents of network packets. It can write packets to standard output or a file.

It is also possible to use tcpdump for the specific purpose of intercepting and displaying the communications of another user or computer.
A user with the necessary privileges on a system acting as a router or gateway through which unencrypted traffic such as Telnet or HTTP passes can use tcpdump to view login IDs, passwords, the URLs and content of websites being viewed, or any other unencrypted information.

The user may apply a **BPF**-based filter to limit the number of packets seen by tcpdump; this renders the output more usable on networks with a high volume of traffic.


(Sources: Wikipedia)