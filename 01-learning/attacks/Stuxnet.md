A malicious computer worm targeting **SCADA (Supervisory Control And Data Acquisition)** systems and believed to be responsible for causing substantial damage to the Iran nuclear progra in 2009.

Stuxnet specifically targets **PLCs** (Programmable Logic Controllers).
Exploiting four zero-day flaws in the systems, functions by targeting machines using the Windows OS and network, then seeking out **Siemens Step7** software.

Stuxnet has three modules:
- A **worm** that executes all routines related to the main payload of the attack
- A **link file** that automatically executes the propagated copies of the worm
- A **rootkit** component responsible for hiding all malicious files and processes to prevent detection of Stuxnet


## How it Works
Stuxnet infects PLCs by subverting the Step-7 software application that is used to reprogram the Siemens SCADA systems.

It is typically introduced to the target environment via an infected USB flash drive, thus crossing any **air gap** (a network security measure employed on one or more computers to ensure that a secure computer network is physically isolated from unsecured networks).
The flash drive contains Windows shortcut files to initiate executable code.
The worm then uses other exploits and techniques such as peer-to-peer **remote procedure call (RPC)** to infect and update other computers inside private networks that are not directly connected to the Internet.
Among these exploits were **RCE** on a computer with Print Sharing enabled, and the **LNK/PIF** vulnerability, in which file execution is accomplished when an icon is viewed in Windows Explorer, negating the need for user interaction.

> Windows automatically executes code specified in shortcut files (.LNK/.PIF files)
> .LNK file is a reference to a local file.
> .PIF file is a shortcut to a MS-DOS application.

The worm then propagates across the network, scanning for Siemens **Step7** software on computers controlling a PLC.

Stuxnet installs malware into memory block of the PLC that monitors the **Profibus** messaging bus of the system.

In the absence of either criterion, Stuxnet becomes dormant inside the computer.
If both the conditions are fulfilled(frequency converter drives attached, and spins within a specified freequency range), Stuxnet introduces the infected rootkit onto the PLC and Step7 software, modifying the code and giving unexpected commands to the PLC while returning a loop of normal operation system values back to the users.



## Unusual Complexity
For its targets, Stuxnet contains code for a **man-in-the-middle attack** that fakes industrial process control sensor signals so an infected system does not shut down due to detected abnormal behaviour.
Such complexity is unusual for malware. The worm consists of a layered attack against three different systems:
- The Windows OS
- Siemens PCS 7, WinCC and STEP7 industrial software applications that run on Windows and
- One or more Siemens S7 PLCs.

Stuxnet is usually large at half a megabyte in size, and written in several different programming languages.

The Windows component of the malware is promicuous in that it spreads relatively quickly and indiscriminately.

### Driver Signing
The malware has both user mode and kernel mode rootkit ability under Windows, and its device drivers have been digitally signed with the private keys of two public key certificates that were stolen from separate well-known companies, JMicron and Realtek.
The **driver signing** helped it install kernel mode rootkit drivers successfully without users being notified.


## How it was Discovered
The timing of th discovery has been attributed to the virus accidentally spreading beyond its intended target due to a programming error introduced in an update.

(Sources: Wikipedia)