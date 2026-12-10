# Distributed Network Protocol 3 (DNP3)
A set of communications protocols used between components in process automation systems.
Its main use is in utilities such as electric and water companies.

Deveoped for communications between various types of data acquisition and control equipment.
It plays a crucial role in SCADA systems, where it is used by SCADA Master Stations (a.k.a. Control Centers), **remote terminal units (RTUs)**, and intelligent electronic devices (IEDs).
It is primarily used for communications between a master station and RTUs or IEDs.
ICCP, the Inter-Control Center Communication Protocol (a part of IEC 60870-6), is used for inter-master station communications.
(Competing standards include the older Modbus protocol and the newer IEC 61850 protocol.)

## What it Does
An RTU monitors the field digital and analog parameters and trasmits data to a SCADA Master Station.
It runs setup software to connect data input streams to data output streams, define communication protocols, and trouble shoot installation problems in the field.

## Security
Because smart grid application generally assume access by third party to the same physical networks and underlying IP infrastructure of the grid, much work has been done to add **Secure Authenticaion** features to the DNP3 protocol.

It is recommended to use DNP3 with **TLS (Transport Layer Security)**, in accordance with **IEC 62351-3**.

## How it works

> **RTU (Remote Terminal Unit)** is a microprocessor-controlled electronic device that interfaces objects in the physical world to a distributed control system or SCADA system by transmitting telemetry data to a master system, and by using messages from the master supervisory system to control connected objects.

RTU monitors data points and generates events when it determines that the data should be reported (for example, when it changes value).
These events are each placed in one of three buffers, associated with "Classes" 1, 2 and 3. (Class 0 is defined as the "static" or current status of the monitored data)

RTU is initially interrogated with what DNP3 terms an **"Integrity Poll"** (a combined Read of Class 1, 2, 3 and 0 data).
This causes the RTU to send all buffered events and also all static point data to the Master station.
Following this, the Master polls for the event data by reading Class 1, Class 2 or Class 3. The reading of the classes can all be performed together or each class can be read at a different rate, providing a mechanism to create different reporting **priorities** for the different classes.
After an Integriy Poll, only significant data changes are sent. This can result in significantly more responsive data retrieval than polling everything, all the time, irrespective of whether it has changed significanlty.


(Sources: Wikipedia)