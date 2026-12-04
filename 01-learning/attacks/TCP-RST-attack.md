# TCP reset attack
(Also known as a forged TCP reset or spoofed TCP reset)

A way to terminate a TCP connection by sending a forged TCP reset packet.

This tampering technique can be used by a firewall or abused by a malicious attacker to interrupt Internet connections.

As of 2025, the Great Firewall of China, Iranian Internet censors, and Indonesian TKPPSE Firewall system are known to use TCP reset attacks to interfere with and block connections as a major method to carry out Internet censorship.

## Use Case
'Computer A' experiences a system crash during an active TCP connection.
Consequently, the 'Computer B' on the other end of the connection, remains unaware of the crash and continues to transmit TCP packets.
Upon rebooting, Computer A receives these residual packets from the disrupted connection.
However, lacking the original context and unable to process them appropriately, Computer A typically issues a TCP reset signal to Computer B.
This reset informs Computer B of the failure in the connection, prompting the user at Computer B to either attempt reestablishing the connection or take alternative actions as necessary.

### Forging TCP resets
It is possible for a third computer to monitor the TCP packets on the connection and then send a "forged" packet containing a TCP reset to one or both endpoints.
The headers in the forged packet must indicate, falsely, that it came from an endpoint, not the forger. This information includes the endpoint IP addresses and port numbers.
Every field in the IP and TCP headers must be set to a convincing forged value for the fake reset to trick the endpoint into closing the TCP connection. Properly formatted forged TCP resets can be a very effective way to disrupt any TCP connection that the forger can monitor.

### Legitimate use
A prototype "Buster" software package was demonstrated in 1995 that would send forged resets to any TCP connection that used port numbers in a short list.
Linux volunteers proposed doing something similar with Linux firewalls in 2000, an open source software, such as Snort used TCP resets to disrupt suspicious connections as early as 2003.


(Sources: Wikipedia)