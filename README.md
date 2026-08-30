# Bank-Net-Architecture
Enterprise Bank Network Design &amp; Implementation using Cisco Packet Tracer
# Enterprise Bank Network Design & Implementation

A complete enterprise network design and simulation for a banking and insurance company using Cisco Packet Tracer. The project models a four-floor bank headquarters with wired and wireless connectivity across multiple departments, inter-floor routing, redundancy, and centralized network services.

## Project Overview

The network was designed for a four-floor banking environment, with each floor hosting multiple departments and approximately 60 users per department across wired and wireless devices.

The network includes:

- 4 floors with multiple departments
- Wired and wireless network connectivity
- Department-based VLAN segmentation
- Layer 2 and Layer 3 switches
- Routers connecting the different floors
- OSPF dynamic routing
- Redundant network connections for fault tolerance
- IPv4 addressing and subnetting
- Centralized DHCP services
- HTTP/Web server
- Email server
- Access points for wireless users
- SSH configuration for secure remote router access
- Port security on access switches
- Trunk links between switches
- Inter-VLAN communication
- Network testing and troubleshooting using Cisco Packet Tracer

## Network Architecture

The network follows a hierarchical network design consisting of:

- **Core Layer** – Provides high-speed connectivity between major parts of the network.
- **Distribution Layer** – Handles routing, VLAN communication, and connectivity between the access and core layers.
- **Access Layer** – Connects end-user devices such as PCs, laptops, printers, and access points.

Redundant connections were included to provide alternative paths in case of link failure.

## Routing

**OSPF (Open Shortest Path First)** was implemented as the dynamic routing protocol.

OSPF allows the routers to:

- Automatically learn routes between floors
- Select the best available path based on cost
- Recalculate routes when a link fails
- Provide dynamic communication between different network segments

## VLAN & IP Addressing

Departments were separated using VLANs to improve network organization and segmentation.

Each department was assigned its own IPv4 subnet, while trunk links were used to carry multiple VLANs between network devices.

## Network Services

The server room contains dedicated servers providing:

- DHCP – Automatic IPv4 address assignment
- HTTP – Internal web services
- Email – Internal email communication

All host devices are configured to obtain their IPv4 addresses dynamically through DHCP.

## Security

Basic network security measures were implemented, including:

- VLAN segmentation
- Switch port security
- Sticky MAC address learning
- Maximum MAC address limits
- Shutdown violation mode
- SSH for secure remote router management
- Console and VTY authentication

## Testing & Troubleshooting

The network was tested using Cisco Packet Tracer to verify:

- Connectivity between departments
- Communication between floors
- DHCP address allocation
- VLAN functionality
- Inter-VLAN routing
- OSPF route propagation
- HTTP communication
- Email communication
- Redundant path availability

The project also involved troubleshooting configuration errors, VLAN/trunk issues, interface problems, and routing connectivity.

## Tools Used

- Cisco Packet Tracer
- Microsoft Visio
- Cisco IOS CLI
- IPv4 Subnetting
- OSPF
- VLANs
- DHCP
- SSH
- HTTP
- Email Services

## Key Skills Demonstrated

**Networking:**  
Network Design • IPv4 Addressing • Subnetting • VLANs • Trunking • OSPF • Inter-VLAN Routing • DHCP • Wireless Networking

**Security:**  
Port Security • SSH • Network Segmentation • Secure Remote Management

**Infrastructure:**  
Hierarchical Network Design • Redundancy • Fault Tolerance • Network Troubleshooting

## Project Goal

The goal of this project was to design and implement a scalable, reliable, and secure enterprise banking network capable of supporting wired and wireless users across a four-floor office building while providing centralized services and dynamic routing.
