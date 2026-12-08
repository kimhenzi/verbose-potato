# Level: Warning

## Connection reset (RST)
`163	14.773904	192.168.127.21	192.168.127.126	TCP	60	135 → 46851 [RST, ACK] Seq=1 Ack=1 Win=2144 Len=0`
(Sources: traces/Cyber4OT_079)

A TCP RST is a segment sent by one side to immediately terminate the connection without following the standard teardown process.

- Intentionally (like rejecting traffic to a **closed port**)
- Due to timeouts, application crashes, or malicious interference
- Early resets usually point to closed ports or firewall rejections, while mid-session resets hint at app crashes, policy drops, or user cancellations
- Frequent or irregular RSTs can signal issues like bad routing, proxy interference, or deliberate tampering (RST floods or injection attacks)
- Combine ACLs (Access Control List), rate limiting, conntrack (connection tracking), and app-level tuning to block fake resets and maintain stable, secure connections

(Sources: LogicMonitor)


# Level: Note

## Ambiguous ACK following Karn's definition
**Karn's algorithm** addresses the problem of getting accurate estimates of the round-trip time for messages when using the Transmission Control Protocol (TCP) in computer networking

Accurate round trip estimates in TCP can be difficult to calculate because of an ambiguity created by **retransmitted segments**.

The round trip time is estimated as the difference between the time that a segment was sent and the time that its acknowledgement was returned to the sender, but when packets are re-transmitted there is an ambiguity: the ACK may be a response to the first transmittion of the segment or to a subsequent re-transmission.

So Karn's algorithm ignores retransmitted segments when updating the round-trip time estimate.

(Sources: Wikipedia)

### TCP DUP ACK after TCP Spurious Retransmission
Wireshark classifies a retransmission as Spurious when the original segment was eventually ACK'd but the sender retransmitted anyway

#### Common causes:
1. Loss of the ACK on the reverse path -- the sender legitimately believes its segment was lost and retransmits, only for the target ACK to arrive moments later.
2. Receiver-side delay in delivering the segment to the application -- the receiver still ACK'd the bytes promptly, but if the application is stalled the next ACK may be delayed. The sender, missing the ACK, retransmits.
3. Also appear in Microsoft-documented Windows 10 / Server stacks where duplicate-ACK fast retransmit logic can fire incorrectly. The same root cause appears on Linux when the SACK timer expires or when the sender's congestion window is collapsed unnecessarily.

(Sources: Industrial Monitor Direct)

### SYN scan of filtered port

#### Scenario:
The initial SYN is sent first, but Nmap sees no reply.
The response could simply be slow. From previous responses (or timing defaults), Nmap knows how long to wait and eventually gives up on receiving one.
A non-responsive port is usually filtered (blocked by a firewall device, or perhaps the host is down), but this one test is not conclusive; perhaps the port is open but the probe or response were simply dropped (networks can be flaky).

So Nmap tries again by resending the SYN probe. After yet another timeout period, Nmap gives up and marks the port `filtered`.
In this case, only one **retransmission** was attempted.
As described in *"Scan Code Algorithms,"* Nmap keeps careful packet loss statistics and will attempt more **retransmissions** when scanning less reliable networks. 

> ##### Adaptive Retransmission
> Nmap tries to be smarter by keeping careful packet loss statistics for each scan against a target.
> If no packet loss id detected, Nmap may retransmit only one when it fails to receive a probe response.
> When massive packet loss is evident, Nmap may retransmit ten or more times. This allows Nmap to scan hosts on fast, reliable networks quickly, while preserving accuracy (at the expense of some speed) when scanning problematic networks or machines.
> Even Nmap's patience isn't unlimited though: at a certain point (ten retransmissions), Nmap will print a warning and give up on further retransmissions. This prevents malicious hosts from slowing Nmap down too much with intentional packet drops, slow responses, and similar shenanigans. That technique is known as *tarpitting* and is commonly used against spammers.
(Sources: nmap.org)


## The SYN packet does not contain a SACK PERM option

### SACK-permitted option (`SACK-PERM`)

**SACK** is an acronym for **S**elective **ACK**nowledgement.

This SACK-permitted and SACK option alters the acknowledgement behaviour of TCP.
- The SACK-permitted option is offered to the remote end during TCP setup as an option to an opening SYN packet.
- The SACK option permits selective acknowledgement of permitted data.

The default TCP acknowledgement behaviour is to acknowledge the highest **sequence number** of in-order bytes.
This default behaviour is prone to cause unnecessary retransmission of data, which can exacerbate a congestion condition that may have been the cause of the original packet loss.

The SACK option allows the receiver to modify the acknowledgement field to describe noncontinuous blocks of received data, so that the sender can retransmit only what is missing at the receivers end.

(Sources: Check Point)


## TCP Port numbers reused

###