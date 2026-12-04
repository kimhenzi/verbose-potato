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