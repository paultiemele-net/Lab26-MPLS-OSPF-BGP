# Lab26-MPLS-OSPF-BGP
This repository contains a hands-on MPLS Layer 3 VPN lab designed to demonstrate how OSPF and BGP work together inside a service provider network to enable end-to-end connectivity between customer sites.

The topology is based on a multi–Autonomous System (AS) architecture:

AS 100 – Customer Edge (CE) router connected to PC1

AS 200 – Service Provider core (PE and P routers) running OSPF and MPLS

AS 300 – Customer Edge (CE) router connected to PC2

Key Technologies Used

MPLS (Label Switching)

OSPF for IGP inside the provider core

eBGP between CE and PE routers

iBGP between PE routers

DHCP for customer LANs

Lab Objectives

Enable communication between PC1 (10.10.10.0/24) and PC2 (70.70.70.0/24)

Understand the role of CE, PE, and P routers

Learn how BGP carries customer routes across an MPLS backbone

Practice real-world service provider routing design

