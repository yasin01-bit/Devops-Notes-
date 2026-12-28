# Networking Notes

## LAN & WAN

- **LAN (Local Area Network):** Home WiFi
- **WAN (Wide Area Network):** Internet

## Ports & Protocols

- **Ports:** Logical endpoints for communication
- **Protocols:** Rules governing data transmission
- These facilitate communication between devices

---

## TCP (Transmission Control Protocol)

TCP (Transmission Control Protocol) is a connection-oriented protocol.

- Connection-oriented
- Requires two devices that "agree" to communicate
- Reliable data transfer
- Ensures data is delivered in order
- Error checking and flow control
- Any bidirectional communication

## UDP (User Datagram Protocol)

UDP (User Datagram Protocol) is a connectionless protocol. It sends data without setting up a connection first

- Simple protocol to send and receive data
- No prior communication needed
- Connectionless
- Fast but less reliable
- Suitable for real-time applications, e.g. streaming, gaming etc.
- DNS
- VPN

---

## OSI Model (Open Systems Interconnection)

- **Application independence:** Applications can work independently of the network. Simplified network management
- **Simplified network equipment management:** Upgrading network equipment is difficult without a standard model
- **Decouples innovations:** Innovations can happen in each layer independently, without affecting the entire system

## 7 Layers of the OSI Model

- **Layer 7, Application:** End user layer, HTTP, FTP, IRC, SSH, DNS
- **Layer 6, Presentation:** Syntax layer, SSL, SSH, IMAP, FTP, MPEG, JPEG
- **Layer 5, Session:** Sync and send to port, APIs, sockets, Winsock
- **Layer 4, Transport:** End-to-end connections, TCP, UDP
- **Layer 3, Network:** Packets, IP, ICMP, IPsec, IGMP
- **Layer 2, Data Link:** Frames, Ethernet, PPP, switch, bridge
- **Layer 1, Physical:** Physical structure, coax, fibre, wireless, hubs, repeaters

## 4 Layers of the TCP/IP Model

1. Application Layer
2. Transport Layer
3. Internet Layer
4. Network Access Layer

---

## DNS

The Domain Name System (DNS) translates human-readable domain names (like `example.com`) into machine-readable IP addresses (like `192.0.2.44`) that computers use to find each other on the internet.

## DNS Components

- **Name Servers:** Load DNS settings and config. Can be authoritative or recursive
- **Zone Servers:** Store information about the domain
- **Records:** Entries in zone file with specific information: record name, TTL, class, type and data

---

## Routing

- Routing is the process of determining paths for data to travel across networks
- It ensures data reaches its destination efficiently
- **Static Routing:** Routes are manually configured. Fixed paths are set by network admins. Simple but not scalable
- **Dynamic Routing:** Routes are automatically updated. Uses routing protocols to find the best path. Scalable and adaptable

## Routing Protocols

- Routing protocols automate route determination and enhance network efficiency
- They are algorithms that determine the best path
- **OSPF (Open Shortest Path First):** Finds the shortest path for data to travel. Routes traffic inside a single network or organization
- **BGP (Border Gateway Protocol):** Routes traffic between different networks and across the internet

---

## Subnetting

- Subnetting is dividing one large network into smaller sub-networks
- This improves efficiency and network management

## CIDR (Classless Inter-Domain Routing)

- **Format:** `IP_address/prefix_length`
- **Example:** `192.168.1.0/24`

---

## NAT (Network Address Translation)

### NAT Process

1. Internal device uses a private IP address
2. Router translates private IP address to a public one
3. Facilitates communication with external networks

### Types of NAT

- **Static NAT:** Maps a single private IP address to a single public IP address
- **Dynamic NAT:** Maps private IP addresses to a
