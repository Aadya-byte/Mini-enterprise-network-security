# Building and Securing a Mini Enterprise Network

## Project Overview

This project focuses on the design, implementation, and security of a simulated mini enterprise network using virtual machines.

The objective was to build a small enterprise-like environment, establish communication between different operating systems, analyse network traffic, and implement basic network security measures.

The lab was developed using Kali Linux, Ubuntu Server, and Windows virtual machines.

## Objectives

- Design and configure a simulated enterprise network.
- Establish communication between multiple virtual machines.
- Perform network scanning and service discovery.
- Analyse network traffic using packet analysis tools.
- Implement basic firewall rules and network security configurations.
- Understand practical network security concepts in a controlled environment.

## Lab Environment

| Component | Purpose |
|---|---|
| Kali Linux | Security testing and network analysis |
| Ubuntu Server | Server environment |
| Windows | Employee workstation simulation |
| VirtualBox | Virtualisation platform |

## Tools and Technologies

- **Nmap:** Network scanning and service discovery.
- **Wireshark:** Network traffic capture and analysis.
- **UFW:** Firewall configuration and traffic control.
- **VirtualBox:** Virtual machine deployment and network configuration.
- **Linux:** Server administration and security configuration.

## Network Architecture

The environment consisted of three virtual machines operating within a simulated private network:

1. Kali Linux – Security testing machine.
2. Ubuntu Server – Enterprise server.
3. Windows – Employee workstation.

The virtual machines were configured to communicate within the lab network.

## Implementation

### 1. Virtual Network Setup
- Deployed Kali Linux, Ubuntu Server, and Windows as virtual machines.
- Configured network interfaces and established connectivity.
- Verified communication between the virtual machines.

### 2. Network Scanning
- Used Nmap to identify active hosts and discover available network services.
- Analysed scan results to understand the network's exposed services.

### 3. Traffic Analysis
- Used Wireshark to capture and inspect network traffic.
- Observed communication patterns and analysed network protocols.

### 4. Firewall Configuration
- Configured UFW on Ubuntu Server.
- Applied firewall rules to control network traffic.
- Verified the resulting network access behaviour.

## Evidence and Screenshots

Screenshots documenting the implementation and testing process are available in the `screenshots/` directory.

Evidence includes:
- Virtual network configuration.
- Network connectivity verification.
- Nmap scan results.
- Wireshark packet analysis.
- UFW firewall configuration.

## Key Learnings

Through this project, I gained practical experience in:

- Virtualised network deployment.
- Linux server administration.
- Network scanning and service discovery.
- Packet capture and traffic analysis.
- Firewall configuration and basic network security.
- Understanding enterprise network architecture.

## Disclaimer

This project was conducted in a controlled virtual lab environment for educational purposes. All scanning and testing activities were performed on systems within the authorised lab scope.

## Author

**Aadya**

Computer Science Engineering – Cybersecurity

[GitHub Profile](https://github.com/Aadya-byte)
