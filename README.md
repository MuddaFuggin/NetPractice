
*This project has been created as part of the 42 curriculum by csimonne.*

# 🌐 *42* Net Practice

## Description

Net Practice is a practical initiation into network configuration. The goal is 
to solve 10 levels of increasing complexity by configuring **IP addresses**, 
**subnet masks**, and **default gateways** to ensure successful communication 
between various network devices (computers, routers, and switches).  You will
also have access to an *evaluation* section where 3 random exercises must be
solved within a 15-minute span.

## Instructions

To launch the training interface, run the `run.sh` file present in the
`./net_practice` folder.
This shell script will launch a web server and open your web browser 
to the dedicated page.
Alternatively : run `python3 -m http.server 49242` (or any port number), 
then navigate to the URL http://localhost:49242.

## Export & Submission

After entering your intranet login, solve each level within the interface.  Use
the **Export button** to save your configuration for each level.  Requirements
for submission: You must place the 10 exported configuration files (one per
level) directly at the root of your repository for submission, as well as this
very file ('README.md').

## Resources and documentation

**All credits to :**  
https://github.com/lpaube/NetPractice  
https://42-cursus.gitbook.io/guide/rank-04/netpractice/theory  
(via https://web.archive.org/)

**AI (Google Gemini) was used as a pedagogical support to :**
- Clarify specific subnetting calculations.  
- Understand general configuration best practices (dos and don'ts).
- Troubleshoot configuration errors and technical hurdles encountered during the
project. 
- Structure and translate this documentation.

## Networking Concepts

This project covers the following fundamental concepts:
- TCP/IP Addressing (IPv4 structure).
- Subnet Masks and CIDR notation.
- Routing: Default gateways and routing tables.
- Hardware: Roles of Routers and Switches.

1. TCP/IP Addressing (IPv4) :  
The "home address" of a device on a network.  It consists of four numbers
(0–255) e.g. `192.168.1.10`  It is used to identify a specific interface on a
network.  
- TCP (Transmission Control Protocol): Manages data delivery, ensuring all
packets arrive reliably and in the correct order.  
- IP (Internet Protocol): Handles the addressing and routing of data to ensure
it reaches the correct destination.

2. Subnet Masks & CIDR :  
A mask defines which part of the IP address is **the Network** and which part is
**the Host**.  
Subnet Mask: `255.255.255.0` means the first three numbers are the network ID.
CIDR Notation: `/24` is a shorthand for that same mask (counting the "1" bits).

3. Default Gateway :  
The "exit door" for a network.  If a computer wants to send data to an IP
address that is not on its local network, it sends it to the Default Gateway
(usually the Router's local IP).

4. Routers vs. Switches :  
- Switch: Connects devices within the same local network (LAN). It uses MAC
addresses.
- Router: Connects different networks together (e.g., your home network to the
Internet, or separate local LANs). It uses IP addresses to direct data between
these distinct networks.

5. Public vs. Private IPs :  
- Private: Used inside a local network (e.g.,192.168.x.x).  They are not
reachable from the Internet.  
- Public: The unique address assigned to your router by your ISP to communicate
with the world.
