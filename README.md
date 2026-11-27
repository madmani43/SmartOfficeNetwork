# SmartOfficeNetwork
1. Project Overview

This project focuses on designing and implementing a multi-campus enterprise network infrastructure using Cisco Packet Tracer.

The network represents an enterprise-style campus environment consisting of a Main Campus, Branch Campus, and Cloud Network. The main campus contains multiple buildings with separate departmental networks, while the branch campus provides connectivity to additional departments.

The network uses VLAN-based segmentation to logically separate departments, multilayer switches for campus network connectivity, routers for communication between different network locations, and dedicated servers for providing network services.

The primary objective is to design a scalable, organized, and manageable network infrastructure that supports communication between different departments and campus locations.

2. Project Objectives

Design a multi-campus enterprise network topology.

Connect the Main Campus and Branch Campus through routers.

Implement departmental network segmentation using VLANs.

Configure multilayer switching for campus connectivity.

Establish trunk connections between network switches.

Provide separate IP addressing schemes for different departments.

Integrate dedicated IT infrastructure and network servers.

Connect the campus infrastructure to an external cloud network.

Provide centralized network connectivity across different locations.

3. Network Architecture

The complete network is divided into three major sections.

A. Main Campus Network

The Main Campus acts as the primary network infrastructure.

It consists of three buildings:

Building A

Administration Department

Human Resources Department

Finance Department

Business Department

Building B

E&C Department

A&D Department

Building C

Student Laboratory

IT Department

The main campus contains:

Cisco 2911 Main Campus Router.

Cisco 3650 Multilayer Switch.

Cisco 2960 Access Switches.

Department-specific PCs and printers.

Web Server.

FTP Server.

B. Branch Campus Network

The branch campus is connected to the main campus through a dedicated router connection.

It consists of:

H&S Department

Staff network.

Dedicated access switch.

Staff workstation.

Network printer.

Student Laboratory

Separate student laboratory network.

Dedicated access switch.

Student workstation.

Network printer.

The branch campus contains:

Cisco 2911 Branch Campus Router.

Cisco 3650 Layer 3 Switch.

Cisco 2960 Access Switches.

C. Cloud Network

The cloud section represents an external network connected to the main campus.

It consists of:

Cisco 2911 Cloud Router.

Email Server.

Separate point-to-point network.

The cloud network is designed to provide an external network segment for enterprise communication and email services.

4. VLAN Configuration and IP Addressing

VLANs are implemented to separate different departments logically and organize network traffic.

VLAN ID

Department

Network Address

VLAN 10

Administration

192.168.1.0/24

VLAN 20

HR

192.168.2.0/24

VLAN 30

Finance

192.168.3.0/24

VLAN 40

Business

192.168.4.0/24

VLAN 50

E&C

192.168.5.0/24

VLAN 60

A&D

192.168.6.0/24

VLAN 70

Student Laboratory

192.168.7.0/24

VLAN 80

IT Department

192.168.8.0/24

VLAN 90

Staff (Branch)

192.168.9.0/24

VLAN 100

Student Laboratory (Branch)

192.168.10.0/24

Subnet Mask: 255.255.255.0 (/24)

Each VLAN has an independent IP subnet to maintain logical separation between departments.

5. WAN and Point-to-Point Addressing

The topology includes separate point-to-point network connections.

Network Connection

IP Network

Main Campus – Branch Campus

10.10.10.0/30

Cloud – Main Campus

10.10.10.4/30

Cloud Router – Email Server

20.0.0.0/30

These connections form the backbone for communication between the different network segments.

6. Networking Technologies Used

VLAN (Virtual Local Area Network)

Used to logically divide the network into separate departmental segments.

Inter-VLAN Routing

Used to enable communication between different VLANs through a Layer 3 routing mechanism, where configured.

Trunking

Used to carry traffic belonging to multiple VLANs over switch-to-switch connections.

Multilayer Switching

Cisco multilayer switches provide Layer 2 switching and Layer 3 routing capabilities.

WAN Connectivity

Routers provide connectivity between the main campus, branch campus, and cloud network.

IP Addressing and Subnetting

Different IP subnets are assigned to individual departments for better network organization.

7. Network Devices Used

Device

Purpose

Cisco 2911 Router

Main, branch and cloud routing

Cisco 3650 Multilayer Switch

Layer 2 and Layer 3 campus switching

Cisco 2960 Switch

Department-level access connectivity

PCs

End-user workstations

Printers

Department printing services

Web Server

Web hosting and HTTP services

FTP Server

File transfer services

Email Server

Email communication services

8. Server Infrastructure

The network topology includes three dedicated servers in the main and cloud network environments.

Web Server

Located in the Main Campus IT Department.

Intended to provide web services through HTTP/HTTPS.

FTP Server

Located in the Main Campus IT Department.

Intended to provide file transfer services.

Email Server

Located in the Cloud Network.

Intended to provide email communication services.

9. Implementation Methodology

The project follows these implementation stages:

Network Planning: Designed the complete multi-campus network architecture.

Device Selection: Selected routers, multilayer switches, access switches, PCs, printers, and servers.

Network Topology Design: Connected the main campus, branch campus, and cloud network.

VLAN Creation: Organized departments into separate VLANs.

IP Addressing: Assigned separate IP subnets to each departmental VLAN.

Switch Configuration: Configured access and trunk connections.

Routing Configuration: Prepared router and Layer 3 switch connectivity.

Server Integration: Added web, FTP, and email server infrastructure.

Network Testing: Planned connectivity and service verification across the network.

10. Testing and Verification

The following tests can be performed to verify the network implementation:

Test

Purpose

ping

Verify IP connectivity

show vlan brief

Verify VLAN creation

show interfaces trunk

Verify trunk connections

show ip interface brief

Check interface status and IP addresses

show ip route

Inspect routing information

Web Server Test

Verify HTTP service

FTP Test

Verify file transfer service

Email Test

Verify email communication

Actual test results should be recorded after executing these tests in Cisco Packet Tracer.

11. Advantages of the Project

Logical separation of departments.

Organized multi-building network infrastructure.

Scalable campus network architecture.

Centralized network connectivity.

Dedicated server infrastructure.

Easier network management and troubleshooting.

Separate network segments for the main and branch campuses.

12. Future Enhancements

Implement dynamic routing protocols such as OSPF.

Configure DHCP for automatic IP address allocation.

Implement Access Control Lists (ACLs).

Introduce network security policies.

Configure redundancy and failover mechanisms.

Implement network monitoring.

Introduce firewall-based network protection.

13. Software and Tools

Cisco Packet Tracer

Cisco IOS Command-Line Interface (CLI)

Networking and TCP/IP Concepts

VLAN and Subnetting Concepts

14. How to Run the Project

1.Install Cisco Packet Tracer.

2.Clone or download this GitHub repository.

3.Locate the .pkt project file.

4.Open the file using Cisco Packet Tracer.

5.Explore the network topology and device configurations.

6.Perform connectivity and server-service tests.

15. Conclusion

This project demonstrates the design of a multi-campus enterprise network using Cisco Packet Tracer. It combines departmental VLAN segmentation, multilayer switching, router-based connectivity, and dedicated server infrastructure.

The project provides practical exposure to enterprise networking concepts, network topology design, IP addressing, VLAN configuration, switching, routing, and network troubleshooting.

16. Author

Manish Koribelli

Computer Networking | Cisco Packet Tracer | Network Design

GitHub: https://github.com/madmani43

Project Type: Academic Networking Project
Platform: Cisco Packet Tracer
Domain: Computer Networks and Enterprise Network Design
