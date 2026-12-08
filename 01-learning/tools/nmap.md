## `-sP`
A legacy flag replaced by `-sn` ("No port scan")

This option tells Nmap not to do a port scan after host discovery, and only print out the available hosts that responded to the host discovery probes.

Often known as a "ping scan"
This is by default one setp more intrusive than the **List Scan (`-sL`)**, and can often be used for the same purposes.

It allows light reconnaissance of a target network without attracting much attention.
Knowing how many hosts are up is more valuable to attackers than the list provided by list scan of every single IP and host name.

### How it works
The default host discovery done with `-sn` consists of an (1) ICMP echo request, (2) TCP SYN to port 443, (3) TCP ACK to port 80, and an (4) **ICMP timestamp request** by default.

When executed by an unprivileged user, only SYN packets are sent (using a `connect` call) to ports 80 and 443 on the target.
When a privileged user tries to scan targets on a local ethernet network, **ARP requests** are used unless `--send-ip` was specified.


## `-sS` TCP SYN (Stealth) Scan
The default and most popular scan option: it can be performed quickly, scanning thousands of ports per second on a fast network not hampered by intrusive firewalls.

SYN scan is relatively unobtrusive and stealthy, since it never completes TCP connections.


(Sources: nmap.org)