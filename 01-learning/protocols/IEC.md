# International Electrotechnical Commission (IEC)

## IEC 61850 Standard
An international standard defining communication protocols for **intelligent electronic devices (IED)** at electrical **substations**.

> Substation is a part of an electrical generation, transmission, and distribution system.
> Substation transform voltage from high to low, or the reverse, or perform any of several other important functions.

### IED, Intelligent Electonic Devices
An integrated microprocessor-based controller of power system equipment, such as circuit breakers, transformers and capacitor banks.

IEDs receive data from sensors and power equipment and can issue control commands, such as tripping circuit breakers if they sense voltage, curent, or frequency anomalies, or raise/lower tap positions in order to maintain the desired voltage level. (Sources: Wikipedia)

In the context of IEC 61850, IED just means a device that implements one of the IEC 61850 communication protocols. Typical examples of IEDs are multi-function protection devices.

## Vulnerabilities
IEC 61850 digital substations replace hardwired copper with Ethernet-based protocols - **GOOSE**, **Sampled Values (SV)** and **MMS** - that were engineered for speed and interoperability, not security. None of these protocols authenticate or encrypt traffic by default, which means an attacker who reaches the right network segment can sniff GOOSE messages to map breakers, inject forged trip commands, replay captured fault data, or flood the process bus to blind protection relays.

The securty layer designed to dfix this - the **IEC 62351** series - exists, but a 2026 peer-reviewed study confirms it is "rarely fully implemented in real-world systems," leaving most substations defended mainly by network nengineering rather than protocol security.

The practical answer is a layered, **defence-in-depth** architecture: strict IT/OT segmentation, unidirectional gateways, protocol-aware intrusion detection, **IEC 62351-6** where devices support it, continuous GOOSE/SV anomaly monitoring, and rigorous vendor remote-access governance.

(Sources: shieldworkz)

## Protocols

### GOOSE
A protocol specified in IEC 61850-7-2 and IEC 61850-8-1 for communication in **SAS (Substation Automation Systems)**. The purpose of GOOSE is the transmission of data defined by a data set. Events can be distributed station-wide by using multicast ethernet addresses (publisher-subscriber).

> The publish-subscribe pattern (pub/sub) is a messaging pattern in which message senders, called publishers, categorise messages into classes (or *topics*), and send them without needing to know which components will receive them.
> Message recipients, called subscribers, express interest in one or more classes and only receive messages in those classes, without needing to know the identity of the publishers.

GOOSE, as well as Sampled Value Service, is an application protocol on top of Ethernet and is usually used in switched Ethernet networks for fast event exchange between substation equipment.
As it sits directly on top of Ethernet it is only applicable in local networks and is not routable by IP routers.

GOOSE is of very simple complexity and can used by much simpler devices than the more complex **MMS** services.
GOOSE can be either configured statically and documented by an **CID/SCL** file or configured dynamically by manipulation of the MMS mapped Goose Control Block via MMS read and write services.

(Sources: libiec61850, Wikipedia)

### Sampled Values (SV)
Specified in IEC 61850-9-2.
A publisher-subscriber type communication.
This protocol is used for information exchange between **Merging Units** and IEDs in a Substation over the Ethernet

The concept of SV communication is that the publisher periodically sends with exactly defined time intervals.
The time interval depends on two factors: measured signal frequency and Samples Per Period (SPP).

SV services also uses a special protocol on top of ethernet for fast distribution of sampled values inside of the substation, according to the publisher/subscriber model.
There can either be a single subscriber (in case of unicast sampled-values) or multiple subscribers.
In the latter case multicast addresses are used and the subscribers (clients) need to be configured to listen to the specified multicast address.
The subscriber address is part of the SVCB (Sampled Values Control Block).

(Sources: libiec61850)