# Multi-Branch Enterprise Network Design (Cisco Packet Tracer)

## 📌 Project Overview

This project simulates a real-world enterprise network consisting of a Headquarters (HQ) and two Branch Offices interconnected via WAN links. The network is designed using Cisco 2911 routers and Cisco 2960 switches, implementing VLAN segmentation, inter-VLAN routing, dynamic routing (OSPF), DHCP services, and Access Control Lists (ACL).

The objective of this project is to design a scalable, segmented, and secure multi-site enterprise network infrastructure using CCNA-level networking concepts.

---

## 🏢 Network Architecture

### Devices Used
- 3 × Cisco 2911 Routers
- Multiple Cisco 2960-24TT Switches
- End-user PCs across all VLANs
- Serial WAN links between HQ and Branch routers

### Topology Structure

- Headquarters (HQ) connected to:
  - Branch Office 1 via WAN
  - Branch Office 2 via WAN
- Each location contains:
  - VLAN 10 – HR
  - VLAN 20 – Admin
  - VLAN 30 – IT

HQ contains multiple access switches connected to a central switch and router to simulate a structured enterprise LAN environment.

---

## 🌐 IP Addressing Design

### WAN Links (/30 Subnetting)
- HQ ↔ Branch Office 1
- HQ ↔ Branch Office 2

Serial DCE/DTE interfaces were used to simulate leased-line WAN connectivity.

### LAN Networks

Each VLAN was assigned a dedicated /24 subnet.

Example structure:

- VLAN 10 (HR)
- VLAN 20 (Admin)
- VLAN 30 (IT)

Each branch and HQ maintain separate subnet ranges to ensure proper network segmentation and scalability.

---

## 🔧 Core Networking Concepts Implemented

### 1️⃣ VLAN Segmentation
- VLAN 10 – HR
- VLAN 20 – Admin
- VLAN 30 – IT
- Access ports assigned per department
- Trunk links configured between switches and routers

### 2️⃣ Inter-VLAN Routing (Router-on-a-Stick)
Subinterfaces configured on routers using:
- 802.1Q encapsulation
- Default gateway per VLAN

This allows communication between VLANs while maintaining logical segmentation.

### 3️⃣ OSPF Dynamic Routing
- OSPF configured across all routers
- All LAN and WAN networks advertised
- Area 0 used for full connectivity

This ensures automatic route exchange and scalability compared to static routing.

### 4️⃣ DHCP Configuration
- DHCP pools created per VLAN
- Gateway addresses excluded
- PCs configured to obtain IP automatically
- Verified using `show ip dhcp binding`

### 5️⃣ Access Control List (ACL)
Extended ACL implemented to:

- Block traffic from HR VLAN to IT VLAN
- Permit all other necessary communication

ACL applied inbound on appropriate router interfaces to enforce departmental access control.

---

## 🔐 Security Implementation

Basic internal segmentation was implemented:

- HR department restricted from accessing IT resources
- Other inter-department communication allowed
- Demonstrates controlled internal access policy

---

## 🧪 Testing & Verification

The following validation steps were performed:

- Intra-VLAN communication testing
- Inter-VLAN routing verification
- Inter-branch connectivity via OSPF
- OSPF neighbor verification (`show ip ospf neighbor`)
- Routing table validation (`show ip route`)
- DHCP allocation verification
- ACL behavior testing

All connectivity and routing tests were successfully validated.

---

## 📡 WAN Configuration

- Serial interfaces used between routers
- DCE side configured with clock rate
- /30 subnet used for efficient point-to-point WAN addressing

---

## 🎯 Project Objectives Achieved

✔ Multi-site enterprise connectivity  
✔ VLAN-based network segmentation  
✔ Dynamic routing implementation  
✔ WAN serial simulation  
✔ Centralized DHCP services  
✔ Access control enforcement  
✔ Structured and scalable network design  

---

## 🛠 Tools Used

- Cisco Packet Tracer
- Cisco 2911 Routers
- Cisco 2960 Switches

---

## 📚 Key Learning Outcomes

This project strengthened practical understanding of:

- Enterprise network design principles
- OSPF dynamic routing
- Router-on-a-Stick configuration
- WAN serial connectivity
- Access Control List implementation
- Structured troubleshooting methodology

---

## 🚀 Future Improvements

- Implement HSRP for gateway redundancy
- Introduce VLAN trunking optimization
- Add network monitoring simulation
- Simulate WAN failure recovery testing
- Implement centralized logging (Syslog concept)

---
