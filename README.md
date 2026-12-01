# 🎓 University Campus Network Design & Implementation
### Cisco CCNA | Cisco Packet Tracer Project

## 📌 Project Overview

This project focuses on designing and implementing a **University Campus Network** using Cisco Packet Tracer. The objective is to build a structured, scalable, and secure networking infrastructure that connects multiple university departments, computer labs, floors, centralized servers, and a separate sub-college branch.

The network uses Cisco routers and switches to establish communication between different departments while maintaining network security through VLANs, Access Control Lists (ACLs), and Switchport Security.

A special feature of this project is the implementation of a **restricted sub-college branch network**, which is allowed to communicate only with the main university server while access to other university networks is restricted.

This project demonstrates practical implementation of networking concepts learned during my Cisco CCNA preparation.

---

## 🏢 Network Infrastructure

The university network consists of the following sections:

### 1. Main University Network

The main campus contains multiple departments connected through routers and switches.

- Library Department
- IT Department
- Admission Department
- Research Department
- Centralized Server Room
- Multiple floors with connected computers and laptops

### 2. Library Department

- Network connectivity across multiple floors.
- Computers and laptops connected through access switches.
- Communication with the main university network.

### 3. IT Department

- Dedicated network infrastructure for IT systems.
- Multiple switches connecting computers and laptops.
- Departmental network connectivity.

### 4. Admission Department

- Dedicated network for admission staff.
- Multiple computers and laptops connected through switches.
- Controlled communication with other university networks.

### 5. Research Department

- Separate network connectivity for research systems.
- Connected to the main university infrastructure.

### 6. Centralized Server Room

A dedicated server room provides centralized network services for the university.

- Main University Server
- DHCP Server
- Research Server
- University FTP Server

### 7. ISP Connectivity

The main university network is connected to an external ISP router to provide external network connectivity.

---

## 🌐 Sub-College Branch Network

One of the important features of this project is the implementation of a separate sub-college branch connected to the main university network.

The branch network has restricted communication to improve network security.

**Communication Policy:**

- The sub-college branch is allowed to communicate with the main university server.
- Communication with other university departments is restricted.
- Access to other internal university networks is controlled using Extended Access Control Lists (ACLs).

This demonstrates how ACLs can be used to implement controlled communication between different networks.

---

## ⚙️ Technologies & Networking Concepts Used

| Technology | Implementation |
|---|---|
| Cisco Packet Tracer | Network design and simulation |
| IPv4 Addressing | Network addressing |
| VLSM | Efficient IP address allocation |
| VLAN | Network segmentation |
| Inter-VLAN Routing | Communication between VLANs |
| OSPF | Dynamic routing |
| DHCP | Automatic IP address allocation |
| Extended ACL | Traffic filtering and access control |
| Switchport Security | Protection against unauthorized devices |
| NAT/PAT | Network address translation |
| LAN Design | Departmental and multi-floor connectivity |

---

## 🔐 Network Security Implementation

Security is an important part of this university network.

The following security mechanisms are implemented:

**1. Access Control Lists (ACLs)**
- Control traffic between different networks.
- Restrict unauthorized communication.
- Allow the sub-college branch to access only the main university server.

**2. Switchport Security**
- Restrict unauthorized devices from connecting to switch ports.
- Control access to the network at Layer 2.

**3. VLAN Segmentation**
- Separate departmental network traffic.
- Organize network devices into different logical networks.

---

## 🎯 Project Objectives

- Design a complete university campus network.
- Connect multiple departments and floors.
- Establish centralized server infrastructure.
- Implement efficient IP addressing using VLSM.
- Configure automatic IP allocation using DHCP.
- Enable interdepartmental communication.
- Implement dynamic routing using OSPF.
- Apply network security using ACLs and Switchport Security.
- Establish controlled communication between the main campus and sub-college branch.
- Provide ISP connectivity.

---

## 🛠️ Tools & Software

- Cisco Packet Tracer
- Cisco IOS Command Line Interface (CLI)

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Enterprise network design and topology planning.
- Router and switch configuration.
- IPv4 addressing and subnetting.
- VLSM calculations.
- VLAN configuration and inter-VLAN routing.
- DHCP configuration and troubleshooting.
- OSPF dynamic routing.
- Extended ACL configuration.
- Switchport Security implementation.
- Network segmentation and access control.
- Multi-department network connectivity.
- Network troubleshooting using Cisco IOS commands.

---

## 🚀 Future Improvements

- Implement redundant links for improved network availability.
- Add wireless connectivity for students and staff.
- Implement additional network monitoring services.
- Improve network redundancy and fault tolerance.
- Expand the network to support additional campus branches.

---

## 📷 Network Topology

The complete university network topology is included in this repository.

It illustrates the main university campus, departmental networks, server room, ISP connection, and restricted sub-college branch.

---

## 👨‍💻 About This Project

This project is part of my hands-on learning journey toward achieving the **Cisco CCNA certification**.

It helped me understand how networking concepts are applied in a real-world university environment, from designing departmental networks to implementing routing, DHCP, and network security.

**Designed and implemented as a practical CCNA networking project using Cisco Packet Tracer.**
