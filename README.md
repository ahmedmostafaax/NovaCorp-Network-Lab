# NovaCorp Network Lab

An enterprise network built and configured step by step in Cisco Packet Tracer. It connects three sites (Cairo HQ, Alexandria, Zagazig) and includes the core services a company network needs.

## Topology
- 3 sites: Cairo (HQ), Alexandria, Zagazig
- Addressing: 10.<site>.<vlan>.0/24
- VLANs: 10 Admin, 20 Sales, 30 IT, 40 Servers, 99 Management

## What is configured
- VLANs and trunking on access and distribution switches
- HSRP on the HQ routers for gateway redundancy
- OSPF between the sites
- NAT for internet access, with a public web server
- DHCP for each branch
- DNS and web server
- Wireless with a WLC and an access point
- Email, FTP, NTP and Syslog services
- Extended ACL so that only the IT VLAN can reach the mail server
- Spanning Tree (STP) checked and verified

## Tools
Cisco Packet Tracer

## Files
- NovaCorp-placement.pkt: the full lab file

## Author
Ahmed Mostafa
