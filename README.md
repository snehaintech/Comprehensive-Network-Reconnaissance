# Comprehensive-Network-Reconnaissance
# Comprehensive Network Reconnaissance & Attack Surface Mapping

## Project Overview
This project demonstrates the process of identifying hosts, running services, operating systems and potential attack vectors in a controlled virtual lab environment.

## Objective
- Perform network reconnaissance.
- Discover live hosts.
- Enumerate running services.
- Identify operating system fingerprints.
- Capture and analyze network traffic.
- Understand the attack surface of a target machine.

## Lab Environment
- Kali Linux
- Metasploitable 2
- Oracle VirtualBox

## Tools Used
- Nmap
- Netdiscover
- Wireshark

## Methodology

### Step 1: Host Discovery
The target system was identified on the network using Netdiscover and Nmap.

### Step 2: Service Enumeration
Nmap service detection was performed to identify open ports and services.

Example Commands:

```bash
nmap -sV <Target-IP>
nmap -A <Target-IP>
```

### Step 3: OS Detection
Nmap was used to identify the operating system running on the target machine.

### Step 4: Packet Capture
Wireshark captured network packets generated during scanning for traffic analysis.

### Step 5: Attack Surface Mapping
All discovered hosts, open ports and services were analyzed to understand the exposed attack surface.

## Security Techniques Used
- Network Reconnaissance
- Host Discovery
- Service Enumeration
- OS Fingerprinting
- Traffic Analysis

## Outcome
This project demonstrates how reconnaissance techniques help identify exposed assets and improve network security awareness.

## Screenshots
Project screenshots are available in the **Screenshots** folder of this repository.
