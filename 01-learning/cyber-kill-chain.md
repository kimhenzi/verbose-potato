Developed by Lockheed Martin, cyber kill chain reveals the phases of a cyberattack: from early reconnaissance to the goal of data exfiltration.
The kill chain can also be used as a management tool to help continuously improve network defence.


## Phases of the Intrusion Kill Chain
1. **Reconnaissance** - Research, identification, and selection of targets
2. **Weaponisation** - Create remote access malware weapon, such as a virus or worm, tailored to one or more vulnerabilities
3. **Delivery** - Transmission of weapon to target (e.g. via email attachments, websites, or USB drives)
4. **Exploitation** - Once delivered, the weapon's code is triggered, exploiting vulnerable applications or systems
5. **Installation** - The weapon installs a backdoor on a target's system allowing persistent access
6. **Command & Control** - Outside server communicates with the weapons providing "hands on keyboard access" inside the target's network
7. **Actions on Objective** - The attacker works to achieve the objective of the intrusion, which can include exfiltration or destruction of data, ransom, or intrusion of another target


## Defensive courses of action
1. **Detect** - Determine whether an intruder is present
2. **Deny** - Prevent information disclosure and unauthorised access
3. **Disrupt** - Stop or change outbound traffic (to attacker)
4. **Degrade** - Counter-attack command and control
5. **Deceive** - Interfere with command and control
6. **Contain** - **Network segmentation** changes

## Alternatives: FireEye's kill chain
1. **Reconnaissance** - Scan for vulnerabilities, researching potential entry points, and identifying potential targets within the organisation
2. **Initial Intrusion** - Exploit vulnerabilities in software or systems, utilising social engineering techniques to trick users, or using other methods to gain initial access
3. **Establish a Backdoor**
4. **Obtain User Credentials** - Keylogging, phishing, or exploiting weak authentication mechanisms
5. **Install Various Utilities** - Remote access Trojans (RATs), keyloggers, etc.
6. **Privilege Escalation / Lateral Movement / Data Exfiltration**
7. **Maintain Persistence** - Evade detection, update their tools, and adapting to any security measures put in place

## Critiques
Traditional cyber kill chain isn't suitable to model the **insider threat**.
The Unified Kill Chain was developed in 2017 to overcome common critiques against the traditional cyber kill chain, by uniting and extending Lockheed Martin's kill chain and MITRE's ATT&CK frame work.
   
(Sources: Wikipedia)

# 1. Reconnaissance with `nmap`

# 2.