<<<<<<< HEAD
# SecureNetOps: Enterprise Network and Security Monitoring Lab

## Project Overview

SecureNetOps is a practical networking and cybersecurity project completed in two phases.

- **Phase 1 – Enterprise Network Design:** A secure enterprise network was designed and configured using Cisco Packet Tracer.
- **Phase 2 – Security Assessment and Monitoring:** A Kali Linux and Ubuntu Server lab was created in VirtualBox to perform service discovery, traffic analysis, system hardening, intrusion detection, incident containment, and recovery validation.

The Packet Tracer environment represents the enterprise network infrastructure, while the Kali–Ubuntu environment demonstrates host-level security testing and defensive monitoring.

---

## Project Objectives

The main objectives of this project were to:

- Design a segmented enterprise network.
- Configure VLANs, trunking, inter-VLAN routing, DHCP, DNS, NAT/PAT, and ACLs.
- Secure device management using SSH.
- Apply port security and disable unused switch ports.
- Build an isolated Kali Linux and Ubuntu Server security lab.
- Identify exposed services using Nmap.
- Compare insecure Telnet traffic with encrypted SSH traffic.
- Harden SSH and Apache services.
- Configure UFW firewall rules.
- Deploy Suricata IDS with custom detection rules.
- Detect ICMP activity and TCP SYN scans.
- Demonstrate incident containment and service recovery.

---

## Phase 1 – Cisco Packet Tracer Enterprise Network

The first phase focused on designing and implementing a secure enterprise network in Cisco Packet Tracer.

### Main Components

- Edge router
- Multilayer core switch
- Department access switches
- Department VLANs
- Server VLAN
- Guest VLAN
- Management VLAN
- DHCP, DNS, and HTTP services

### Main Configurations

The following networking and security controls were implemented:

- VLAN creation and department segmentation
- Trunk links between switches
- Inter-VLAN routing using switch virtual interfaces
- Centralized DHCP with helper addresses
- DNS and HTTP services
- Default routing between the core switch and edge router
- NAT/PAT for external network access
- Access control lists for guest, finance, and HR networks
- SSH-based device management
- Management VLAN configuration
- Port security on access ports
- Shutdown of unused ports
- Assignment of unused ports to a black-hole VLAN

### Packet Tracer Topology

![Packet Tracer Enterprise Topology](evidence/screenshots/packet-tracer-enterprise-topology.png)

This topology shows the complete enterprise network, including the edge router, multilayer core switch, access switches, departments, server network, and external connectivity.

---

## Phase 2 – Kali Linux and Ubuntu Security Lab

### Lab Architecture

| System        | Role                                       | IP Address          |
|---------------|--------------------------------------------|---------------------|
| Kali Linux    | Authorized security assessment workstation | `192.168.200.10`    |
| Ubuntu Server | Protected server                           | `192.168.200.20`    |
| Lab network   | VirtualBox internal network                | `192.168.200.0/24`  |

The Kali and Ubuntu machines used two virtual adapters:

- One NAT adapter for Internet access
- One internal adapter for isolated security testing

---

## Network Validation

The lab network was first tested from both systems.

### Kali Validation

![Network Validation from Kali](evidence/screenshots/network-validation-from-kali.png)

This screenshot confirms the Kali network interfaces, IP configuration, routing table, Internet connectivity, and successful communication with the Ubuntu server.

### Ubuntu Validation

![Network Validation from Ubuntu](evidence/screenshots/network-validation-from-ubuntu.png)

This screenshot confirms the Ubuntu network interfaces, IP configuration, routing table, Internet connectivity, and successful communication with Kali Linux.

---

## Baseline Security Assessment

A baseline Nmap scan was performed before applying security controls.

![Baseline Nmap Assessment](evidence/screenshots/baseline-nmap-assessment.png)

The initial assessment identified:

| Port     | Service| Initial State |
|----------|--------|---------------|
| `22/tcp` | SSH    | Open          |
| `23/tcp` | Telnet | Open          |
| `80/tcp` | HTTP   | Open          |

This baseline provided a reference point for measuring the effectiveness of the later hardening steps.

---

## Telnet and SSH Traffic Analysis

### Telnet Plaintext Analysis

![Telnet Plaintext Analysis](evidence/screenshots/telnet-plaintext-analysis.png)

Wireshark analysis showed that Telnet transmitted session information in readable plaintext. This demonstrated why Telnet is unsafe for remote administration.

### SSH Encrypted Analysis

![SSH Encrypted Analysis](evidence/screenshots/ssh-encrypted-analysis.png)

The SSH session appeared encrypted and unreadable in Wireshark. This confirmed that SSH provides better protection for authentication details and remote command traffic.

---

## Server Hardening

The Ubuntu server was hardened by:

- Removing the Telnet service
- Confirming port 23 was no longer listening
- Disabling direct root login through SSH
- Limiting SSH authentication attempts
- Reducing the SSH login grace period
- Disabling X11 forwarding
- Hiding detailed Apache version information
- Disabling Apache server signatures
- Disabling HTTP TRACE
- Disabling directory indexing
- Applying UFW firewall rules

![Server Hardening Validation](evidence/screenshots/server-hardening-validation.png)

The final hardening validation confirmed that SSH and Apache remained available, while Telnet was removed and filtered.

---

## Suricata IDS Monitoring

Suricata IDS was installed and configured to monitor the Ubuntu lab interface.

Two custom rules were created:

- **SID 1000001** – ICMP ping detection
- **SID 1000002** – TCP SYN scan detection

### ICMP Detection

![ICMP Alert](evidence/screenshots/ICMP-alert.png)

This screenshot shows Suricata detecting ICMP echo requests sent from Kali Linux to the Ubuntu server.

### TCP SYN Scan Detection

![TCP SYN Alert](evidence/screenshots/TCP-SYN-Alert.png)

This screenshot shows Suricata detecting an authorized Nmap TCP SYN scan against the Ubuntu server.

---

## Incident Containment

A temporary UFW rule was used to block the Kali source address after the scan was detected.

![Incident Containment](evidence/screenshots/incident-containment.png)

The containment test confirmed that:

- SSH became filtered
- HTTP became filtered
- Web requests timed out

This demonstrated how a detected source could be temporarily isolated during an incident.

---

## Recovery and Final Validation

After the containment test, the temporary firewall rule was removed and normal access was restored.

![Recovery and Final Validation](evidence/screenshots/recovery-and-final-validation.png)

The final validation confirmed:

| Control                | Result              |
|------------------------|---------------------|
| UFW firewall           | Active              |
| SSH                    | Active and hardened |
| Apache                 | Active and hardened |
| Suricata               | Active              |
| TCP 22                 | Open                |
| TCP 23                 | Filtered            |
| TCP 80                 | Open                |
| ICMP detection         | Successful          |
| TCP SYN scan detection | Successful          |
| Incident containment   | Successful          |
| Service recovery       | Successful          |

---

## Technologies and Tools

### Networking

- Cisco Packet Tracer
- Cisco routing and switching
- VLANs
- Trunking
- Inter-VLAN routing
- DHCP
- DNS
- NAT/PAT
- ACLs
- SSH
- Port security

### Security

- Kali Linux
- Ubuntu Server
- VirtualBox
- Nmap
- Wireshark
- tcpdump
- OpenSSH
- Apache HTTP Server
- UFW
- Suricata IDS
- jq

---

## Repository Structure

```text
SecureNetOps/
├── README.md
├── SecureNetOps_Final_Project_Report.pdf
├── SecureNetOps_Enterprise_Network.pkt
└── evidence/
    └── screenshots/
        ├── baseline-nmap-assessment.png
        ├── ICMP-alert.png
        ├── incident-containment.png
        ├── network-validation-from-kali.png
        ├── network-validation-from-ubuntu.png
        ├── packet-tracer-enterprise-topology.png
        ├── recovery-and-final-validation.png
        ├── server-hardening-validation.png
        ├── ssh-encrypted-analysis.png
        ├── TCP-SYN-Alert.png
        └── telnet-plaintext-analysis.png
```

---

## Key Learning Outcomes

Through this project, I improved my practical understanding of:

- Enterprise network design
- Network segmentation
- Routing and switching
- Access control
- Linux server administration
- Service discovery
- Packet analysis
- Secure remote administration
- Firewall configuration
- Intrusion detection
- Incident containment
- Recovery validation
- Security evidence preparation

---

## Ethical Scope

All scans, packet captures, traffic tests, IDS rules, and firewall actions were performed only inside systems owned and controlled within the SecureNetOps lab.

This project is intended for education, defensive security practice, authorized laboratory testing, and portfolio demonstration.

The techniques shown in this repository must not be used against systems without permission.

---

## Author

**Krishan Sivaprakasham**  
Bachelor of Information and Communication Technology  
Department of ICT, Faculty of Technology  
South Eastern University of Sri Lanka

---


=======
# SecureNetOps-Enterprise-Security-Lab
Enterprise network design, Linux server hardening, traffic analysis, Suricata IDS monitoring, and incident-response lab.
>>>>>>> a602a93cb40b9f904cc8184cc259305ced516dde
