Multi-Site Enterprise Network Design & Implementation

A professional Cisco Packet Tracer project simulating a multi-branch enterprise network for Emerging Technologies CC, an IT company in Namibia. This project demonstrates network design, configuration, and security across five geographically separated branch offices.

Project Overview

Emerging Technologies CC is expanding from its headquarters in Swakopmund to four additional branches: Windhoek, Gobabis, Oshakati, and Keetmanshoop. The network supports 350 employees, with future scalability for up to 2,000 devices. Each branch hosts at least two departments on separate subnets. All employees must communicate seamlessly while maintaining departmental security.

This project focuses on designing, configuring, and testing a secure, scalable, and fully functional enterprise network using Cisco Packet Tracer.

Objectives

Design a cohesive network connecting all five branches

Ensure reliable and secure inter-departmental and inter-branch communication

Implement an efficient IP addressing scheme and VLANs for departmental separation

Configure dynamic routing and automated IP allocation

Enforce network security policies

Key Design Decisions
Topology

Mesh topology between branches for redundancy and reliability

Multiple paths allow OSPF to reroute traffic in case of link failure

IP Addressing

VLSM (Variable Length Subnet Masking) to efficiently allocate addresses

Example:

Swakopmund (150 users): /25 subnet

Keetmanshoop (40 users): /27 subnet

Reserved 10.0.16.0/21 range for future growth

Scalability

Designed for easy expansion as the company grows to 2,000 employees

Configuration & Protocols

OSPF (Open Shortest Path First): Dynamic routing between all routers, self-healing network paths

DHCP: Automatic IP allocation for all PCs, eliminating manual setup

ACLs (Access Control Lists): Department-level security; prevents pinging between departments within the same branch

Router Security: Enabled secret passwords to prevent unauthorized access

Testing & Verification

Verified OSPF neighbor relationships

Checked DHCP pools and automatic IP assignment

Tested ACLs to ensure proper security enforcement

Used ping commands to confirm connectivity:

 Between departments in different branches

 Blocked between departments in the same branch

Tools & Technologies

Cisco Packet Tracer for simulation and testing

Subnetting & VLANs for efficient network segmentation

OSPF & DHCP for dynamic routing and automated IP management

ACLs & Router Security for access control and protection

Outcome

Designed and implemented a professional, multi-branch network from scratch

Efficient IP addressing and departmental VLAN separation

Reliable connectivity using OSPF with redundancy

Automated client IP management and security policies enforced

Fully tested and verified network operations