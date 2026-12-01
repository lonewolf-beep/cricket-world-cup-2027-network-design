# Cricket World Cup 2027 – Hotel Network Design

## Project Overview

This project was completed as part of my **CSE 421 Computer Networks** course. The objective was to design and configure a network infrastructure for five participating cricket teams during the ICC Cricket World Cup 2027 in South Africa.

The network connects the hotels of Bangladesh, India, Pakistan, Sri Lanka, and Afghanistan using Cisco Packet Tracer. Each hotel has its own LAN, while the routers are interconnected to allow communication between different countries.

The project focuses on implementing different networking concepts, including subnetting, VLSM, dynamic and static routing, DHCP, DNS, email servers, web servers, and network connectivity testing.

## Objectives

- Design a network topology connecting five country-specific hotels.
- Divide the given IP address block using VLSM.
- Configure routers and assign IP addresses to interfaces.
- Implement RIP and static routing.
- Configure DHCP for automatic IP assignment.
- Set up a centralized DNS server.
- Configure email servers for all five hotels.
- Configure web servers for Bangladesh and India.
- Establish communication between all network segments.

## Network Topology

The network consists of five routers, each representing a country's hotel.

- **Bangladesh:** Connected directly to India and also connected to the shared network segment.
- **India:** Connected to Bangladesh and Sri Lanka.
- **Pakistan:** Connected to Afghanistan and the shared network segment.
- **Sri Lanka:** Connected to India and the shared network segment.
- **Afghanistan:** Connected only to Pakistan.

Bangladesh, Pakistan, and Sri Lanka share a common network segment through a switch. Afghanistan communicates with the rest of the network through Pakistan.

## IP Addressing and VLSM

The base network used in this project is `10.51.0.0/16`. The address was derived from the last four digits of the group member's student ID, following the instructions provided in the project brief.

VLSM was used to allocate IP addresses based on the number of hosts required for each hotel.

| Network | Network Address | Subnet Mask | Hosts Required |
|---|---|---|---:|
| India Hotel | 10.51.0.0/23 | 255.255.254.0 | 300 |
| Pakistan Hotel | 10.51.2.0/24 | 255.255.255.0 | 220 |
| Bangladesh Hotel | 10.51.3.0/24 | 255.255.255.0 | 180 |
| Sri Lanka Hotel | 10.51.4.0/24 | 255.255.255.0 | 150 |
| Afghanistan Hotel | 10.51.5.0/25 | 255.255.255.128 | 120 |
| Bangladesh–India Link | 10.51.6.0/30 | 255.255.255.252 | 2 |
| India–Sri Lanka Link | 10.51.6.4/30 | 255.255.255.252 | 2 |
| Pakistan–Afghanistan Link | 10.51.6.8/30 | 255.255.255.252 | 2 |
| Shared Segment | 10.51.6.16/29 | 255.255.255.248 | 3 routers |

The larger hotel networks were allocated first, and smaller subnets were assigned to point-to-point router connections.

## Routing Configuration

Different routing methods were used based on the requirements of the project.

### RIP (Routing Information Protocol)

RIP Version 2 was configured on Bangladesh, India, and Sri Lanka routers to exchange routing information dynamically.

### Static Routing

Static routes were configured on Pakistan and India routers to reach specific remote networks.

### Default Routing

Afghanistan uses a default route pointing toward Pakistan. This ensures that traffic destined for other networks is forwarded through Pakistan.

### Alternate Routing

An alternate route was configured for India to reach Bangladesh if the direct Bangladesh–India connection becomes unavailable. This was implemented using a floating static route with a higher administrative distance.

## Network Services

### DHCP

DHCP was implemented to automatically assign IP addresses to PCs.

- Bangladesh provides DHCP for its own LAN, Pakistan, and Sri Lanka.
- India has its own DHCP configuration.
- Afghanistan has its own DHCP configuration.
- DHCP relay (`ip helper-address`) was used to forward DHCP requests from Pakistan and Sri Lanka to Bangladesh's DHCP server.

### DNS

Pakistan hosts the central DNS server for the entire network.

DNS records were configured to resolve the web server and email server domain names to their respective IP addresses.

### Email Servers

Each hotel has its own email server:

- Bangladesh – `mail.bangladesh.com`
- India – `mail.india.com`
- Pakistan – `mail.pakistan.com`
- Sri Lanka – `mail.srilanka.com`
- Afghanistan – `mail.afghanistan.com`

### Web Servers

Dedicated web servers were configured for Bangladesh and India.

- `www.bangladesh.cricket.com`
- `www.india.cricket.com`

These websites can be accessed by devices across the network using the centralized DNS server.

## Devices Used

The project was implemented using Cisco Packet Tracer and includes:

- 5 Routers
- Switches for the shared network segment
- PCs representing hotel staff and media personnel
- Printers in each hotel
- 5 Email Servers
- 1 Central DNS Server
- 2 Web Servers

## Concepts Practiced

Through this project, I worked with the following networking concepts:

- IPv4 addressing
- VLSM and subnetting
- Router interface configuration
- Static routing
- RIP Version 2
- Floating static routes
- Default routes
- DHCP and DHCP relay
- DNS configuration
- Email server configuration
- Web server configuration
- Network troubleshooting
- End-to-end connectivity testing

## How to Run

1. Download the `project.pkt` file from this repository.
2. Open Cisco Packet Tracer.
3. Load the downloaded `.pkt` file.
4. Wait for the network devices to initialize.
5. Test connectivity using the Command Prompt on any PC.
6. Use `ping` to test connectivity between devices in different hotel networks.
7. Open the web browser on a PC and access the Bangladesh or India website using its domain name.
8. Test the email configuration between different hotel email accounts.

## Project Files

- `project.pkt` – Cisco Packet Tracer network topology and configurations.
- `Project Documentation.pdf` – IP addressing tables, VLSM allocation, DHCP pools, DNS records, and router configurations.

## Limitations

This is a simulated network created for academic purposes using Cisco Packet Tracer. It does not represent a real hotel network deployment.

The network uses IPv4 and a single central DNS server. Internet connectivity and redundant DNS infrastructure were not included in the simulation.

## Conclusion

This project gave me practical experience in designing and configuring a multi-network infrastructure. Instead of configuring only a single LAN, I had to connect multiple networks, manage IP address allocation, configure routing protocols, and provide services that could be accessed from different locations.

It also helped me understand how different networking components work together to establish communication across multiple networks.
