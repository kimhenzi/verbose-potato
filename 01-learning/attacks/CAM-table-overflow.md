Switches pass packet along without any otehr ports "hearing" what was said -- or even knowing the data got passed at all.
But there's a way to overwhelm a switch so that it broadcasts every message it sees, which is called a CAM table overflow attack.

A CAM table overflow attack is a hostile act performed against a network switch in which a flood of bogus MAC addresses is sent to the switch. This flood of data causes the switch to dump the valid addresses it has in its CAM database tables in an attempt to make room for the bogus information. After that happens, a switch's default behaviour is to broadcast normally private messages to all ports.

## CAM (Content-Addressable Memory)
Also known as associative storage. It's a special type of computer memory used in specific use cases.
Unlike RAM, CAM compares the **search data** against a table of **stored data** and returns the address of any matching data.
In switches, CAM tables store the MAC addresses for different devices on its ports.

## The Damage From CAM Overflow Attacks
Opportunities for eavesdropping aren't the only consequence of a CAM table overflow attack.
Another side effect of overwhelming the switch is to get it to the point that it seizes up and goes down. If the switch can't handle so many inbound requests well, it can result in a DoS attack.

(Sources: CBT Nuggets)