## General Knowledge

<details>
<summary>Hardware</summary>
## Hardware

#### Base 2
* Base10 for Humans - Base2 for Computers
* A bit -  A magnetic charge. 0 is negative, 1 is positive.
* When you stick a magnet to your computer, it messes the bits.
* Can be known as **Binary Data/Number**

#### Understanding Bits vs Bytes
* Processing Power is based on bits that can be processed at any one time

```
*  1 byte  -  8 bits - 256
*  2 bytes - 16 bits - 65,536  
*  3 bytes - 24 bits -   
*  4 bytes - 32 bits -   
```

#### Signed vs Unsigned Byte
* Unsigned - Positive Numbers
![unsigned-bit](https://cl.ly/815db0d0cbe9/Image%202019-02-26%20at%204.03.00%20PM.png)
* Signed - Positive and Negative Numbers (Two's Compliment)
![signed-bit](https://cl.ly/ce51ec74ec20/Image%202019-02-26%20at%204.05.55%20PM.png)

#### Processing Units (PU)
* Graphics Processing Unit (GPU) - Pixels on a screen
* Sound Processing Unit (SPU) - Sound wave
* Core Processing Unit (CPU) - Logic (Add/Subtract Numbers)

#### Firmwares & BIOS
* Firmwares are the first programming language (1 & 0s) 
* BIOS - Basic Input Output System (Most basic firmware)
* Main BIOS runs before Operating System. Someone has to physically program that in.

#### Temporary & Persistent Memory
* RAM - Volatile/Temporary
* Hard Drive - Non-volatile/Persistent
</details>

<details>
<summary>Programming Knowledge</summary>

## Programming Knowledge
* Compiler (C, C++, Java) - changes from human readable language to bits
* Transpiler (Haxe --> C++) - changes from human readable code to another human readable code
* Programming languages are tools for developers not the computer.
* Programming Languages need a compiler for that specific language because that language is unique.

#### Interpreters, Compilers & JIT Compilation
* Interpreter 
    * Easy Debugging
    * Slower
* Compiler
    * Harder Debugging
    * Faster
* JIT Compiler
    * Half Interpreter/Half Compiler

#### Programming, Scripting & Markup Language
![programming-languages](https://cl.ly/90d98fa07870/Image%202019-02-26%20at%205.48.38%20PM.png)

#### Programming Paradigm
* Paradigm - A pattern or model
    * Assembly - Line upon line. Precept upon precept.
    * Procedural - Set of subroutines (functions)
    * Functional - Functions ONLY, functions are the values
    * OOP - Object Oriented Programming (All about manipulating and accessing objects)
 
</details>

## Networking

<details>
  <summary>Overview</summary>
  
## Overview and Benefits of Computer Networks 

#### What is a network?
* A network is nothing more than "2 connected computers sharing resources with one another"
* It is composed of 2 main aspects:
    * Physical Connection (wires, cables, wireless media)
    * Logical Connection (data transporting across the physical media)
* SOHO (Small Office & Home Office) Network
![SOHO Network](https://cl.ly/877e063ea6be/Image%202019-02-25%20at%2011.47.23%20AM.png)

#### Networking Rules (Protocols)
* Computers in a network must use the same procedures/rules for sending and receiving data. We call these **Communication Protocols**
* Data **must be delivered uncorrupted**. If it is corrupted, it is useless. (There are exceptions)
* Computers in a network must have an **origin** and **destination** (IP & MAC Address)
* Computers communicate with each other with **protocols**.
* Protocols - Rules governing how machines exchange data with one (Phone call, Driving car)
* Physical Protocols - Medium (Wiring), connections (Port), and signal (Voltage level on wire)
* Logical Protocols - Software controlling how and when data is transferred to computers
* Networks depend on many different type of protocols in order to work properly (HTTP, POP3, SMTP, IMAP, FTP).

#### Media Access Control (MAC) Addresses
* **Physical**
* OSI 2 (Data Link) | TCP/IP 1 (Network Interface)
* Ex: `00:21:70:6f:06:f2`
* Six bytes (48 bits), Usually represented Hexadecimal
    * First 3 bytes (24 bits) are assigned by the IEEE to the manufacturer (Dell, HP)
       * Originally Unique Identifier (OUI)
    * Last 3 bytes (24 bits) are usually assigned sequentially:
       * Allows for uniqueness; duplications are rare
* Allows internetwork communication via hubs, switches, routers (Connecting to local devices)

#### Internet Protocol Version 4 (IPv4) Addresses
* **Logical**
* OSI 3 (Network) | TCP/IP 2 (Internet)
* Ex: 192.168.1.131 (Dotted Decimal Format)
* Allows network-to-network communication via routers (Check your Gmail account)

#### Internet Protocol (IP) vs Media Access Control (MAC)
![IP vs MAC](https://cl.ly/322459eede2f/Image%202019-02-25%20at%2012.54.12%20PM.png)

#### Why Build a Network?
* Faster, more efficient modes of communication.
* Standard policies and procedures.
* Backup and Recovery Support (redundancy)
* Cost Savings

#### How Networks Impact Daily Life
* IM, Wikis, Blogs, Podcasting change the way we communicate.

#### Benefits of Networking
* Prior to networks, computers could not communicate. Transferring data was time-consuming and labor-intensive.
* Centralized File Management Benefits, Security, & Config Management
* Shared Resources Capabilities
* Increased Speed, greater productivity & cost savings

</details>

<details>
  <summary>OSI Model</summary>

## Open Systems Interconnection (OSI) Model Overview

#### Reviewing the OSI Model
* A Conceptual Framework showing us how data moves through networks
* It is not implemented in the real world, rather **TCP/IP** is.
* Breaks down complex task of network communications into 7 layers
    * Upper (Host) Layers
         * Handled by host computer and performs application functions (data formatting, encryption, connection management)
    * Lower (Media) Layers
         * Provide **network-specific** functions (routing, addressing, flow control)
![OSI Model](https://cl.ly/079e4ddbf926/Image%202019-02-25%20at%204.23.53%20PM.png)

#### OSI Communication
![OSI Communication](https://cl.ly/e6f3eeec898e/Image%202019-02-25%20at%2012.37.58%20PM.png)

#### OSI Model Benefits
* Reduces Complexity - Breaks network communication into smaller parts
* Standardizes Interfaces
* Facilitates Modular Engineering - Allows network hardware & software to communicate with one another
* Ensures Interoperable Technology - Prevents changes in 1 layer from affecting other layers

#### Data Encapsulation & Decapsulation
* Occur when data moves down and up the OSI model
* **Encapsulation**
    * Occurs when we send data from a computer
    * Add chunks of information to network data (IP, MAC)
* **Decapsulation**
    * Occurs when we receive data at a computer
    * Remove chunks of information from network data
![encapsulation-decapsulation](https://cl.ly/2ec06c924860/Image%202019-02-25%20at%204.38.13%20PM.png)

#### Summary
* OSI 1 deals with the physical cables and network adapters
* OSI 2 deals with **frames** and talks via MAC Addresses
* OSI 3 deals with **packets** and talks via IP Addresses
* OSI 4 deals with **segments** and talks via TCP/UDP Protocols
* OSI 5 - 7 deals with the Data that we receive from the internet

#### OSI 1 - Physical Layer (Media, Signal & Binary Transmission)
* Physics of the Network
     * Communicates in bits (1/0)
     * Signaling, cabling, connectors (no protocols)
* Typical Issues: 
     * Cabling issues, swapping physical adapter cards

#### OSI 2 - Data Link Layer (Physical Addresses [MAC])
* The "Switch" Layer
* Provides physical transmission of the data
* Ensures that messages are delivered to the proper device on a LAN using hardware addresses (MAC)
* Translates messages from OSI 3 to OSI 1

#### OSI 3 - Network Layer (Path Determination & IP Address Finding)
* The "Routing" Layer
* Provides addressing and routing services
* Places 2 addresses in the packet: Source & Destination Adddresses
* Internet Protocol (IP) - Primary network protocol used on the internet (IPv4, IPv6)

#### OSI 4 - Transport Layer (End-to-End Connections & Reliability)
* "Post Office" layer (TCP [Transmission Control Protocol], UDP [User Datagram Protocol])
* Ensures that data arrives safely at its destination
* **Segments** and reassembles data into a data stream

#### OSI 5 - Session Layer (Interhost Communication)
* Responsible for setting up, managing, and tearing down sessions between OSI 6
* Coordinates communication between systems (Start, Stop, Restart)

#### OSI 6 - Presentation Layer (Data Representation & Encryption)
* Ensures that data transferred from one system's OSI 7 can be read by the OSI 7 on another computer.
* Character encoding; acts as the translator and formatter (English, Chinese characters, etc)
* Application Encryption (HTML Converted to ASCII Format)

#### OSI 7 - Application Layer (Network Process to Application)
* Where users communicate to the computer 
* The interface between apps and the network
* Apps don't reside in OSI 7, but instead interfaces with OSI 7 Protocols (Chrome interfaces with the HTTP Protocol)
* Ex: Google Chrome, Gmail, Outlook
</details>

<details>
  <summary>TCP/IP</summary>

## TCP/IP

#### TCP/IP Model
* TCP/IP Suite is the most common used protocol suite in networking.
* The protocol suite in which the internet was built.
* The standard for computer networking
![TCP/IP Model](https://cl.ly/a22c9148b4b0/Image%202019-02-25%20at%204.53.05%20PM.png)

#### Network Layer Protocols
* ARP - Address Resolution Protocol
    * Resolves IP Addresses to MAC Address
    * Finds the hardware address of a host from a known IP Address
    * Without ARP, nothing can communicate across the network
![ARP](https://cl.ly/9bba16e9a99f/Image%202019-02-25%20at%204.57.10%20PM.png)
* IPv4 - Internet Protocol Version 4
    * Primary internet protocol
    * Addresses and transports data from one network node to another
    * "The Moving Truck of the Internet" - moves data computer A - internet - computer B
    * 32bit - ~4.2billion addresses (ex: 192.168.1.1)
* IPv6 - Internet Protocol Version 7
    * Next generation of Internet Protocol
    * 128 bit - 340TTT addresses
* ICMP - Internet Control Message Protocol
    * PING command - Sends management messages between systems
    * provides error checking and reporting functionality (Tool for troubleshooting networks)

#### Transport Layer Protocols
* Transmission Control Protocol (TCP)
    * Connection-oriented: 3 way handshake (syn -> syn/ack -> ack)
    * Reliable delivery (assures by error-checking/data sequencing)
* User Datagram Protocol (UDP)
    * Connectionless (syn -> syn -> syn)
    * Unreliable delivery (used for streaming real-time data (VoIP, video, audio))
* TCP vs UDP
    * TCP packets are much larger than UDP packets
    * If you want reliability : use TCP
    * If you want speed : use UDP

#### Application Layer Protocols
* Management 
    * DNS - Domain Name Services (Converts domain name to IP Address)
    * NTP - Network Time Protocol (Automatically synchronized clocks on network devices)
    * SNMP - Simple Network Management Protocol (Collects network information for management and maintenance)
* Remote Authentication
    * Telnet - Telecommunication Network (TCP)
         * Provides a virtual terminal protocol logging into and managing devices remotely (not used)
    * SSH - Secure Shell (TCP)
         * Looks and acts like Telnet, but is encrypted (mostly used)
* File Transfer
    * FTP - File Transfer Protocol (TCP)
        * Transfers files between systems
        * Auth with username and password
    * TFTP - Trivial File Transfer Protocol (UDP)
        * Very simple, can send and receive files, no authentication
* Mail Application
    * SMTP - Simple Mail Transfer Protocols (TCP) 
         * Used for **sending** email, transferring between mail servers
    * POP3 - Post Office Protocol v3 (TCP)
         * Used for **receiving** email, designed for intermittent connectivity
    * IMAP4 - Internet Message Access Protocol v4 (TCP)
         * Allows users to access email on servers & either read or download the email to the client machine
* Browser
    * HTTP - Hypertext Transfer Protocol (TCP)
        * Provides for browsing services for WWW
    * HTTPS - Hypertext Transfer Protocol Secure (TCP)
        * Provides for access to resources on WWW, encrypts via TLS/SSL
    * TLS/SSL - Transport Layer Security / Secure Socket Layer (TCP)
        * Cryptographic protocols for enabling secure online data transfer activities (TLS has replaced SSL)
* Voice over IP (VoIP)
    * SIP - Session Initiation Protocol (TCP)
        * Sets up voice and video calls over the internet (Connect to Skype)
    * RTP - Real-Time Transport Protocol (UDP)
        * The standard for delivering audio/video on the internet. (On the call on Skype)
</details>

<details>
  <summary>Topologies, Cables & Ports</summary>

## Network Topologies 
* Topology - The way in which constituent parts are interrelated or arranged
![WAN](https://cl.ly/87ef0cc51b38/Image%202019-02-25%20at%201.04.45%20PM.png)

#### Local Area Network (LANs)
* A collection of computers and other networked devices that fit within the scope of a single physical network
    * Usually restricted to a particular geographic region (resides on only 1 location)
    * Office building, home office, classroom

#### Wide Area Network (WANs)
* Internetwork that connects multiple sites and spans large geographic region. 
    * Usually employ both routers and public links
    * Internet, Different building on campus, etc

#### Peer-to-Peer Architecture
* All computers are on network are peers
* No dedicated servers
* No centralized control over shared resources
* Any individual machine can share its resources 
* All computers on the network can act as client or server
![Peer-to-Peer](https://cl.ly/1d2ac5b10db8/Image%202019-02-25%20at%201.06.59%20PM.png)
* Advantages
    * Easy to install & configure
    * Does not depend on the presence of a dedicated server
    * Inexpensive to purchase and operate
* Disadvantages
    * Security applies only to a single resource
    * Each machine must be backed up individually

#### Client/Server Architecture
* Network is composed of clients & servers
* Servers provided centralized resources (files, printers, authentication)
* Clients receive; servers provide
* Advantages
    * Centralized user accounts, security, and access to network admins
    * More powerful servers == more efficient access to network resources
    * Single password for network logon delivers access to all resources
* Disadvantages
    * Server failure renders a network unusable or loss of network resources
    * Dedicated hardware and specialized software add to cost of ownership
    * Complex and need expert staff

#### Common Network Components
* Network Devices
    * Router - Connects LANs to other LANs; Routes traffic across the internet
    * Firewall - Protects network from malicious data packets
    * Switch - Connects devices together within a LAN
* Common Servers
    * Authentication - Manages access control on the network (Microsoft Active Directory)
    * File - Stores and Dispenses files
    * Mail - Handles email functions 
    * Printer - Manages all printers
    * Web - Manages web-based activities on the network (Microsoft IIS & Apache)
    * Application - Manages Applications
    * Database - Stores data (MySQL, Microsoft SQL Server)

#### Physical Network Topologies
* Useful in planning a network (physical layout)
* Shows the network on a map (precise arrangement of network cabling)
* Assists in understanding signal flow

#### Star Topology
* All devices are connected (switch/hub)
* Used in most large and small networks
* Central device is a single point of failure
![Star Topology](https://cl.ly/d5038b7d290b/Image%202019-02-25%20at%201.55.11%20PM.png)

#### Mesh Topology
* Each device is connected to every other device by separate cabling
* Highly redundant and fault-tolerance
* Used in WANs, Expensive to install

#### Hybrid Topology
* A combination of multiple physical topologies
* Almost all networks are Hybrid Network Topologies
![Hybrid Topology](https://cl.ly/2dec6c0709ac/Image%202019-02-25%20at%202.39.52%20PM.png)

#### Physical Network Design Criteria
* Cost?
* Ease of installation & Maintenance? 
* Peer-to-peer or client/server?
* Fault tolerance?  
* Security?
* What kind of applications will run? 
* How many clients & servers will be attached?

## Network Devices

#### Network Interface Card (NIC)
* Network Adapter installed on your Computer
* Provides the Physical & Electrical connections to the network media
* Built directly into the Motherboard or an expansion card
![Network Interface Card Examples](https://cl.ly/1925061b2062/Image%202019-02-25%20at%203.12.19%20PM.png)

#### Hubs (Replaced by Switch)
* OSI Layer 1 (Physical)
* Multi-port repeater --> Send data to hub, and hub sends it to every other computer (Inefficient)

#### Switch
* OSI Layer 2 (DataLink)
* Connects Devices Together
* Memorizes MAC Address of Each Device Connected via **MAC Address Table**
* Pays attention to **Source** & **Destination** MAC Addresses
     * Goes from 1 source port to 1 destination port
     * Designed for High Bandwidth
     * Standard in today's network infrastructure
![Switch](https://cl.ly/3e740493297a/Image%202019-02-25%20at%203.53.53%20PM.png)

#### How Switches learns MAC Address
* Switches learn MAC addresses by **Source** MAC address
* Whenever you send a packet of information, it includes
    * Source MAC Address (Where information is coming from)
    * Destination MAC Address (Where information goes to)
* MAC Addresses are recorded to the **MAC Address Table** when data is transferred between computers
* If MAC Address is not known, it sends the source packet data to ALL ports and then populates the MAC Address of the Destination to the MAC Address Table.

#### Wireless Access Point (WAP)
* Not a wireless router
* WAP is a bridge (extends the wired network onto the wireless network)
* Allows mobile users to connect to a wired network, wirelessly.
* Think of it as a **Wireless Switch** with Network Security Safeguards
![WAP](https://cl.ly/6b67f68808d1/Image%202019-02-25%20at%203.54.16%20PM.png)

#### Routers
* Used to connect different networks together
* Typically called the **Default Gateway** when communicating with other computers outside of our network
* Routes traffic between Networks using **IP Addresses** (doesn't talk about MAC Addresses)
* OSI Layer 3 (Network)
![Routers](https://cl.ly/6a8ee177c976/Image%202019-02-25%20at%203.54.33%20PM.png)

#### Packet Routing Access
![Packet Routing Access](https://cl.ly/bfac3169de40/Image%202019-02-25%20at%203.43.17%20PM.png)

#### Firewalls
* Protects LAN from Malicious activity on the internet
* Every single Computer has a built-in firewall in their system

#### Dynamic Host Configuration Protocol (DHCP) Server
* Automatically assigns IP Addresses to hosts
* Most servers use DHCP Servers
* Alternative is **Static IP Addressing** (Nobody does this anymore though)

#### All-in-one Small Office, Home Office (SOHO) Device
* Router, Firewall, Switch, Wireless Access Point, DHCP Server

## Network Cabling

#### Importance of Network Cabling
* If your cable doesn't work, then your network won't either
* Wireless networks use cables too

#### Types of Network Cabling
![types-of-network-cables](https://cl.ly/2a02ccac8a6c/Image%202019-02-25%20at%203.56.42%20PM.png)

#### Twisted Pair Copper Cable
* 4 Twisted Pairs of Wire
* Balanced Pair operation (+/- signals)
* Why are they twisted? To help reduce interference
* 100M Maximum distance
* Shielded Twisted Pair
    * Additional shielding protects against electrical interference
    * Requires electrical ground
* Unshielded Twisted Pair
    * No shielding
    * Most common LAN cabling
![twisted-pair](https://cl.ly/2a1740764438/Image%202019-02-25%20at%203.58.41%20PM.png)

#### Copper Cable Categories
* Category 5
    * 3-4 twists/inch of cable - 100Mb/s Ethernet
* Category 5e
    * More twists/inch than Category 5e - 1Gb/s Ethernet
* Category 6
    * More twists/inch than Category 6 - 10Gb/s Ethernet

#### Fiber Optic Cabling
* Glass or Plastic Fiber that carries light
    * High bandwidth (100Gb/s)
    * Long distances
    * Immune to Electromagnetic Interference (EMI)
    * Does not emanate Signals
* 2 Types:
    * Multi-mode Fiber (MMF) - LAN, 6 miles, 
    * Single-mode Fiber (SMF) - WAN, 40 miles, more expensive

#### Copper Wiring Standards 
* 2 Standards (568A & 568B [newer and more recommended])
* Criteria for Cable Selection - Cost? Distance? Interference? Speed?
* Straight-through Wiring
    * used to connect non-similar devices (switch to router, computer to switch, switch to WAP)
* Crossover Wiring
    * used to connect similar devices (computer to computer, switch to switch, router direct to host)

## Networking Ports

#### Why we need ports
* Network Application Multitasking
* Ports allow you to associate packets with TCP/IP protocols
* Network services are assigned a port number (DNS, HTTP, SMTP, FTP, POP3, TELNET, etc)
* A computer has 1 IP and MAC address, it needs ports to differentiate network protocols and services
* Firewalls filter network traffic by port numbers
* TCP/IP has 65,536 ports available
![well-known-ports](https://cl.ly/e12f6ebeb5f1/Image%202019-02-25%20at%206.38.22%20PM.png)

## IP Addresses

#### IP & MAC Addresses reviewed
* IP Addresses
    * Network (OSI 3)
    * Logical
    * network-to-network communication via routers (WAN)
* MAC Addresses
    * Data Link (OSI 2)
    * Physical
    * internetwork communication via hubs, switches, routers (LAN)

#### IP Address Components
* An IP Address is broken down into 2 parts:
    * Network Address (Uniquely identifies each network - 192.168.x.x)
    * Host Address (Uniquely identifies each machine on a network - xxx.xxx.1.1)
* Network Address + Host Address = IP Address
* Class A (128:16m), B (16k:65k), C(2m:254) of IPv4
![identifying-classes](https://cl.ly/9d261619e6a3/Image%202019-02-25%20at%206.48.29%20PM.png)

## Subnetting 
* Subnet === smaller networks
* Subnet - Process of breaking up class A, B & C networks into smaller, more manageable networks.
* We borrow host bits to create more sub-networks for class A, B, or C network.
* When you borrow host bits, you increase the amount of sub-networks
* Sharding is to Databases as Subnetting is to Networks

## Planning a Network
* Planning keeps the process focused and organized
* Good plans produce the best results
* Clients and Employers Expect it
* Define Specific Areas to Improve
    * Improved Communications and Data Sharing (Wikipedia, Email)
    * Automated Business Processes (Digitize Paper-based processes)

#### The Overall Process
![process](https://cl.ly/49c19fb00c70/Image%202019-02-25%20at%204.44.54%20PM.png)
</details>

## Languages

<details>
<summary>Python</summary>

![python2-vs-python3](https://cl.ly/816813/Image%202019-03-14%20at%206.23.42%20PM.png)

## Variables and Strings
![variables](https://cl.ly/29def7/Image%202019-03-16%20at%209.30.48%20AM.png)
![variables-2](https://cl.ly/168ae1/Image%202019-03-16%20at%209.31.25%20AM.png)
![indexing](https://cl.ly/e8b4fe/Image%202019-03-16%20at%2010.34.40%20AM.png)
![function](https://cl.ly/bb40e9/Image%202019-03-16%20at%2010.35.02%20AM.png)
![basic-oop](https://cl.ly/536225/Image%202019-03-16%20at%2010.35.30%20AM.png)
![formatting](https://cl.ly/1422b7/Image%202019-03-16%20at%2010.36.42%20AM.png)
![formatting-2](https://cl.ly/e357a5/Image%202019-03-16%20at%2010.36.55%20AM.png)
![formatting-3](https://cl.ly/c7c8a7/Image%202019-03-16%20at%2010.37.36%20AM.png)
![formatting-4](https://cl.ly/f6d80e/Image%202019-03-16%20at%2010.38.18%20AM.png)
![formatting-strings-alignment](https://cl.ly/aaf202/Image%202019-03-16%20at%2010.37.52%20AM.png)
![formatting-number](https://cl.ly/df2d4e/Image%202019-03-16%20at%2010.38.30%20AM.png)
![getting-user-input](https://cl.ly/ce1cbb/Image%202019-03-16%20at%2010.38.53%20AM.png)
![user-input](https://cl.ly/be8687/Image%202019-03-16%20at%2010.39.08%20AM.png)
![string-built-in-functions](https://cl.ly/3ddba6/Image%202019-03-16%20at%2010.39.27%20AM.png)

## If Statements & Functions
![if-statement](https://cl.ly/369d6c/Image%202019-03-16%20at%2010.44.59%20AM.png)
![functions](https://cl.ly/2fde44/Image%202019-03-16%20at%2010.47.27%20AM.png)
![function-summary](https://cl.ly/330b14/Image%202019-03-16%20at%2010.47.50%20AM.png)

## Lists
![list-definition](https://cl.ly/2aadc4/Image%202019-03-16%20at%2010.49.02%20AM.png)
![finding-an-item-in-list](https://cl.ly/f791bd/Image%202019-03-16%20at%2010.51.53%20AM.png)
![sort-lists](https://cl.ly/59ccec/Image%202019-03-16%20at%2010.53.40%20AM.png)
![slices](https://cl.ly/549937/Image%202019-03-16%20at%2010.49.34%20AM.png)

## Dictionaries
![dictionary](https://cl.ly/1be90c/Image%202019-03-17%20at%2012.29.38%20AM.png)
![dictionary-loop](https://cl.ly/8241f4/Image%202019-03-17%20at%2012.30.33%20AM.png)
![dictionary-loop-2](https://cl.ly/f41728/Image%202019-03-17%20at%2012.30.59%20AM.png)

## Tuples
![tuple](https://cl.ly/cdb022/Image%202019-03-17%20at%2012.33.06%20AM.png)
![list-tuple](https://cl.ly/9b9482/Image%202019-03-17%20at%2012.33.39%20AM.png)
![assigning-multiple-variables](https://cl.ly/a1153a/Image%202019-03-17%20at%2012.34.48%20AM.png)

## Exception Handling
![exception-handling](https://cl.ly/524311/Image%202019-03-16%20at%2010.52.20%20AM.png)

## Loops
![for-loops](https://cl.ly/2003be/Image%202019-03-16%20at%2010.52.48%20AM.png)
![while-loops](https://cl.ly/2440c1/Image%202019-03-16%20at%2010.53.15%20AM.png)
![range-loop](https://cl.ly/aece67/Image%202019-03-16%20at%2010.57.06%20AM.png)
![range-loop-2](https://cl.ly/7ef4a5/Image%202019-03-16%20at%2010.57.27%20AM.png)

## Stdin Stdout
![input-output](https://cl.ly/3e9ebf/Image%202019-03-17%20at%2012.36.48%20AM.png)
![file-input-output](https://cl.ly/f655ad/Image%202019-03-17%20at%2012.37.22%20AM.png)
![stream-object](https://cl.ly/b4e7a8/Image%202019-03-17%20at%2012.38.58%20AM.png)
![file-position](https://cl.ly/d5094f/Image%202019-03-17%20at%2012.39.15%20AM.png)
![automatically-close-file](https://cl.ly/ed6448/Image%202019-03-17%20at%2012.40.17%20AM.png)
![file-modes](https://cl.ly/19b39a/Image%202019-03-17%20at%2012.40.40%20AM.png)
![file-modes-2](https://cl.ly/d4d308/Image%202019-03-17%20at%2012.40.57%20AM.png)
![carriage-return-line-feed](https://cl.ly/273d16/Image%202019-03-17%20at%2012.41.24%20AM.png)

## Modules
![modules](https://cl.ly/3f4407/Image%202019-03-17%20at%2012.44.00%20AM.png)
![import-module](https://cl.ly/4b366b/Image%202019-03-17%20at%2012.44.12%20AM.png)
![import-module-2](https://cl.ly/06c18d/Image%202019-03-17%20at%2012.44.36%20AM.png)
![import-module-3](https://cl.ly/017c46/Image%202019-03-17%20at%2012.45.05%20AM.png)
![name-main](https://cl.ly/eb0cec/Image%202019-03-17%20at%2012.47.27%20AM.png)

</details>

<details>
<summary>Golang</summary>

</details>

<details>
<summary>Javascript</summary>

</details>

<details>
<summary>React</summary>

## Overview
![components](https://cl.ly/f6b899/Image%202019-03-30%20at%2011.29.32%20PM.png)
![inheritance](https://cl.ly/0a29d2/Image%202019-03-30%20at%2011.29.56%20PM.png)
![state](https://cl.ly/54bfb3/Image%202019-03-30%20at%2011.30.23%20PM.png)
![this-set-state](https://cl.ly/dd643d/Image%202019-03-30%20at%2011.30.38%20PM.png)
![this-set-state-2](https://cl.ly/997306/Image%202019-03-30%20at%2011.30.58%20PM.png)
![props](https://cl.ly/c08bf6/Image%202019-03-30%20at%2011.31.25%20PM.png)
![lifecycle-methods](https://cl.ly/a8f88f/Image%202019-03-30%20at%2011.31.46%20PM.png)


## Theory
![classes](https://cl.ly/778b49/Image%202019-03-17%20at%2010.10.51%20PM.png)
![animal-class](https://cl.ly/2bd793/Image%202019-03-17%20at%2010.12.17%20PM.png)
![lion-extend-animal](https://cl.ly/72234e/Image%202019-03-17%20at%2010.12.55%20PM.png)
![bear-extend-animal](https://cl.ly/7f4aa2/Image%202019-03-17%20at%2010.13.22%20PM.png)
![instances](https://cl.ly/5367e3/Image%202019-03-17%20at%2010.14.00%20PM.png)
![DOM](https://cl.ly/a7b942/Image%202019-03-18%20at%2010.44.51%20PM.png)

## Lifecycle Methods
![component-did-mount](https://cl.ly/7398fb/Image%202019-03-22%20at%2010.01.59%20PM.png)
![component-will-unmount](https://cl.ly/62a7e0/Image%202019-03-22%20at%2010.02.35%20PM.png)


## Promises
![resolve](https://cl.ly/ef50ea/Image%202019-03-30%20at%2011.23.00%20PM.png)
![reject](https://cl.ly/ca8d76/Image%202019-03-30%20at%2011.23.11%20PM.png)

## React Router
![code](https://cl.ly/eb3104/Image%202019-03-30%20at%2011.18.22%20PM.png)
![npm-install](https://cl.ly/1f99f5/Image%202019-03-30%20at%2011.18.46%20PM.png)
![link](https://cl.ly/1c466d/Image%202019-03-30%20at%2011.20.52%20PM.png)
![props-children](https://cl.ly/232f12/Image%202019-03-30%20at%2011.28.04%20PM.png)
![header-file](https://cl.ly/fce509/Image%202019-03-30%20at%2011.28.29%20PM.png)
![summary](https://cl.ly/1ba4d0/Image%202019-03-30%20at%2011.28.55%20PM.png)


## Looping through data

```js
import React, { Component } from 'react';
import PROJECTS from './data/projects';

class Project extends Component {
  render() {
    const { title, image, description, link } = this.props.project;
    return (
      <div style={{display: 'inline-block', width: 300, margin: 10}}>
        <h3>{title}</h3>
        <img src={image} alt='profile' style={{ width: 200, height: 120}}/>
        <p>{description}</p>
        <a href={link}>{link}</a>
      </div>
    )
  }
}

class Projects extends Component {
  render() {
    return (
      <div>
        <h2>Highlighted Projects</h2>
        <div>
          {
            PROJECTS.map(project => {
              return (
                <Project key={project.id} project={project}/>
              );
            })
          }
        </div>
      </div>
    )
  }
}

export default Projects;
```


## Class

``` js
class Animal {
  constructor(name, age) {
    this.name = name;
    this.age  = age;
  }

  speak() {
    console.log('I am', this.name, 'and I am', this.age, 'years old');
  }
}

const animal1 = new Animal('Simba', 3);
animal1.speak();
console.log(animal1);
```

## Class Extends 
```js
class Lion extends Animal {
  constructor(name, age, furColor, speed) {
    // Inherit name, age proprties from Animal Class
    super(name, age);

    this.furColor = furColor;
    this.speed    = speed;
  }

  roar() {
    console.log('Roooaar!', this.furColor, 'fur, and I can run', this.speed, 'miles an hour');
  }
}

const lion1 = new Lion('Mufasa', 20, 'golden', 25);
lion1.speak();
lion1.roar();
console.log(lion1);
```

## State
![state](https://cl.ly/74ca3f/Image%202019-03-17%20at%2010.28.04%20PM.png)
![setState-toggle](https://cl.ly/72c0c1/Image%202019-03-17%20at%2010.36.09%20PM.png)
![cleaner-way](https://cl.ly/a67c3d/Image%202019-03-17%20at%2010.45.17%20PM.png)
![wrong-way](https://cl.ly/1d6ca6/Image%202019-03-17%20at%2010.38.35%20PM.png)
![wrong-way-2](https://cl.ly/cf568a/Image%202019-03-17%20at%2010.39.24%20PM.png)
![right-way](https://cl.ly/10c466/Image%202019-03-17%20at%2010.38.45%20PM.png)
![right-way-2](https://cl.ly/d68d5b/Image%202019-03-17%20at%2010.39.03%20PM.png)
![recalls-render](https://cl.ly/c315c6/Image%202019-03-17%20at%2010.39.49%20PM.png)

## React Directory Structure
![react](https://cl.ly/b1d84e/Image%202019-03-17%20at%2010.06.40%20PM.png)

## src/index.js
```js
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';

ReactDOM.render(<App/>, document.getElementById('root'));
```

## src/App.js
```js
import React, { Component } from 'react';

class App extends Component {
    render() {
        return (
            <div>
                <h1>Hello!</h1>
                <p>My name is Ben. I'm a software engineer.</p>
                <p>I'm always looking forward to working on meaningful projects.</p>
            </div>
        )
    }
}

export default App;
```
</details>

## DevOps
<details>
<summary>Shell Scripting</summary>

## Variable Usage

``` sh
#! /bin/bash

ABC="123" or `123`
echo $ABC
echo {$ABC}456
```

#### Local Variables
`local DEF=456`
* Can only be accessed within the function
* Only functions can have local variables
* Best practice to keep variables local in functions

## If Statements

``` sh
if [ condition ]; then
  command 1
elif [ condition-2 ]; then
  command 2
else 
  command n 
fi
```

``` sh
if [ $(($age%10%5)) == 0 ]; then
  color='\[\033[35m\]'
else
  color='\[\033[33m\]'
fi
```

## Case Statement

``` sh
case "$A" in 
  [Ss]tart)
    echo "Script Started"
    ;; 
  [Ss]top)
    echo "Script Stopped"
    ;;
  *)
    echo "Please enter start or stop"
    ;;
esac
```

## Functions

``` sh
#! /bin/bash
hello() {
  for NAME in $@
  do
    echo "Hello $NAME"
  done
  goodbye
}

goodbye() {
  echo "goodbye now!"
}

hello Jason Dan Ryan
```

## Parameters

``` sh
script.sh param1 param2 param3

$0: "script.sh"
$1: "param1"
$2: "param2"
$3: "param3"

$@: "iterable from $1-$9 that you can perform a for loop over
Note: if you don't want $1..$N to be in $@, simply use the shift command

$?: "contains the return code of the previously executed command"
```

## For Loop

``` sh
for ITEM in ITERABLE_1 ITERABLE_N;
do
  command 1
  command 2
  command n
done
```

## While Loop

``` sh
while [ $condition -le 5 ]
do
  command 1
  command 2
  ((condition++))
done
```

``` sh
while true
do
  read -p "1: Show disk usage. 2: Show uptime. " CHOICE
  case "$CHOICE" in
    1) 
       df -h
       ;;
    2)
       uptime
       ;;
    *)
       break
       ;;
  esac
done
```

## Accepting User Input (STDIN)

``` sh
read -p "Enter a username: " USER
```

``` sh
while [ "$CORRECT" != "y" ]
do
  read -p "Enter your name: " NAME
  read -p "Is ${NAME} correct? " CORRECT
done
```

#### Reading a file Line by Line
``` sh
LINE_NUM=1
while read LINE
do
  echo "${LINE_NUM}: ${LINE}"
  ((LINE_NUM++))
done < etc/fstab

``` sh
grep "abc" /etc/fstab | while read LINE
do
  echo "abc: ${LINE}
done
```

## Tests

```
[ -OPTION FILE_PATH|STRING ]
```

#### File Operators
* `-e` exists
* `-s` exists && is not empty
* `-f` exists && is a regular file
* `-r` readable
* `-w` writable
* `-x` executable
* `-d` a directory

#### String Operators
* `-z` !string
* `-n` string
* `STR1 != STR2`
* `STR1 == STR2`

#### Arithmetic Operators
* `"$a" -eq "$b"` === 
* `"$a" -ne "$b"` !==
* `"$a" -lt "$b"` <
* `"$a" -le "$b"` <=
* `"$a" -gt "$b"` >
* `"$a" -ge "$b"` >=

## Exit Status / Return Code
* 0 = success
* 1 - 255 = error
* $? contains the exit status
* A && B -- execute B only if A is TRUE
* A || B -- execute B only if A is not TRUE

## Wildcards
* \* - matches 0+ characters `a*.txt` ==> `abcdef.txt`
* ? - matches 1 character `a?.txt` ==> `ab.txt`
* \ - escape character. Use if you want to match a wildcard character. `*\?`
* [] - Matches any of the characters included between the brackets. Matches 1 character. 

`[aeiou]`, `[!aeiou]`, `[a-g]`, `[3-6]`

```
* [[:digit:]] - 0-9
* [[:lower:]] - a-z
* [[:upper:]] - A-Z
* [[:alpha:]] - a-z A-Z
* [[:alnum:]] - a-z A-Z 0-9 
* [[:space:]] - \n \t \s
```

## Logging
* Logs are the who, what, when, where, and why.
* Output may scroll off the screen
* Script may run unattended (via cron, etc)

#### Syslog
* Syslog standard uses **facilities** and **severities** to categorize messages
  * Facilities - kern, user, mail, daemon, auth, local0, local7
  * Severities - emerg, alert, crit, err, warning, notice, info, debug
* Log file locations are configurable: `/var/log/messages`, `/var/log/syslog`

#### Logging with `logger`
* By default creates `user.notice` messages

``` sh
logger -t <TAG> -p <FACILITY.SEVERITY> "Message"
logger -t myscript -p local0.debug "Message"

logger -i -s -t myscript "Message" (-i includes PID, -s displays on Screen)
```  

## Debugging
* -x Prints commands as they execute
    * Called an x-trace, tracing, or print debugging
    * set +x to turn off debugging inside scripts
* -e Exits on error
* -v Prints entire code when script is executed
* Can be combined like this `#! /bin/bash -xev`

#### PS4
* Controls what is displayed before a line when using the `-x` option
* The default value is `+`
* Variables: `$BASH_SOURCE`, `$LINENO`, `$FUNCNAME[n]`

## Ping
* `-c COUNT` 
* `-w WAITTIME` 

## Shell Script Order and Checklist
1. #! /bin/bash
2. Comments / File Headers
3. Global Variables
4. Functions (use local variables)
5. Main Content
6. Exit with an Exit Status (exit <STATUS> at various exit points)

## Summary
* Use shell scripts to automate repetitive work
* Shell scripts can be shortcuts -- you don't have to remember everything.

</details>

<details>
<summary>Docker</summary>

## Overview
* It can be difficult matching library dependencies, OS's across the development team, docker helps solve that problem.
* `docker run <program> cat /etc/*release*`

![overview](https://cl.ly/de68ea307d3a/Image%202019-03-03%20at%208.56.39%20PM.png)
![container-vs-vm](https://cl.ly/1324d4f8d35c/Image%202019-03-03%20at%208.59.26%20PM.png)
![container-vs-image](https://cl.ly/c6ee4370fb03/Image%202019-03-03%20at%209.00.54%20PM.png)

## Docker Commands

#### Run Containers
`docker run <program>`
![start-a-container](https://cl.ly/1d5c6c961e5e/Image%202019-03-03%20at%209.03.19%20PM.png)

![start-with-tag](https://cl.ly/d5a905020760/Image%202019-03-03%20at%209.23.31%20PM.png)

![attach-detach](https://cl.ly/3594b9529163/Image%202019-03-03%20at%209.24.30%20PM.png)

![run-stdin](https://cl.ly/025f03de92e1/Image%202019-03-03%20at%209.25.26%20PM.png)

![port-mapping](https://cl.ly/523f8620b4b0/Image%202019-03-03%20at%209.28.26%20PM.png)

![volume-mapping](https://cl.ly/3dd53bdd99d8/Image%202019-03-03%20at%209.29.42%20PM.png)

#### List, Stop, Remove Containers
`docker ps`
![list-containers](https://cl.ly/3104f0a0ce9b/Image%202019-03-03%20at%209.05.11%20PM.png)

`docker stop`
![stop-container](https://cl.ly/cb97bae34360/Image%202019-03-03%20at%209.06.05%20PM.png)

`docker rm`
![remove-container](https://cl.ly/d7479e2d954a/Image%202019-03-03%20at%209.06.40%20PM.png)

#### Docker Images
`docker images`
![list-images](https://cl.ly/f7dbb93d070f/Image%202019-03-03%20at%209.07.04%20PM.png)
![creating-an-image](https://cl.ly/0401935c4b19/Image%202019-03-04%20at%208.20.39%20PM.png)
![dockerfile](https://cl.ly/040d231e0e4c/Image%202019-03-04%20at%208.21.48%20PM.png)
![layered-architecture](https://cl.ly/f2744c1a379f/Image%202019-03-04%20at%208.22.32%20PM.png)
![containerize-everything](https://cl.ly/a341464733d8/Image%202019-03-04%20at%208.23.40%20PM.png)

`docker rmi <program>`
![remove-images](https://cl.ly/a9ebc12ef559/Image%202019-03-03%20at%209.07.34%20PM.png)

`docker pull <program>`
![download-image](https://cl.ly/5838798b3bbd/Image%202019-03-03%20at%209.08.02%20PM.png)

`docker exec <container_name> <command>`
![execute-a-command](https://cl.ly/55f8d4d33b21/Image%202019-03-03%20at%209.09.28%20PM.png)

#### Command vs Entrypoint
* CMD parameters are replacable, it will run everytime, but will be replaced with additional **docker run** parameters.
![command](https://cl.ly/cbe6cf5e74bc/Image%202019-03-04%20at%208.38.18%20PM.png)

* ENTRYPOINT parameters are to be appended, any parameters that you add on `docker run`, will be **appended** onto the entrypoint, rather than replaced.

![command-vs-](https://cl.ly/2ee7946c63bd/Image%202019-03-04%20at%208.42.43%20PM.png)

#### Environment Variables
![env-vars](https://cl.ly/a8eb33331a17/Image%202019-03-04%20at%208.44.38%20PM.png)
![env-var-2](https://cl.ly/e49902f9e7ce/Image%202019-03-04%20at%208.45.19%20PM.png)

#### Docker Compose
* Instead of running `docker run <program>` individually, you can cluster them together using `docker compose`
![docker-compose](https://cl.ly/df553f8aa552/Image%202019-03-04%20at%2010.14.44%20PM.png)
![docker-compose-file](https://cl.ly/d32cb7f7a41e/Image%202019-03-04%20at%2010.17.37%20PM.png)

#### Docker Swarm
![docker-swarm](https://cl.ly/8b181371bde2/Image%202019-03-04%20at%2010.22.49%20PM.png)
![deploy-services](https://cl.ly/34a223f627f8/Image%202019-03-04%20at%2010.23.28%20PM.png)

#### Docker Networking
![docker-networks](https://cl.ly/84deb850944f/Image%202019-03-04%20at%2010.28.00%20PM.png)
![user-defined-networks](https://cl.ly/7920adc6a0d4/Image%202019-03-04%20at%2010.28.54%20PM.png)

#### YAML
![yaml](https://cl.ly/8f38f7cda962/Image%202019-03-04%20at%2010.31.29%20PM.png)
![yaml-2](https://cl.ly/93a76252b52a/Image%202019-03-04%20at%2010.31.57%20PM.png)
![yaml-3](https://cl.ly/a9c1e3914bb9/Image%202019-03-04%20at%2010.32.16%20PM.png)
![yaml-4](https://cl.ly/6e8feb763b1d/Image%202019-03-04%20at%2010.32.55%20PM.png)
</details>

<details>

<summary>Kubernetes</summary>

</details>

<details>
<summary>Amazon Web Services (AWS)</summary>

## Introduction
![module-layout](https://cl.ly/a54f85/Image%202019-03-12%20at%201.53.26%20PM.png)
![aws](https://cl.ly/6d31c9/Image%202019-03-12%20at%201.56.00%20PM.png)
![six-advantages](https://cl.ly/45eeef/Image%202019-03-12%20at%202.02.22%20PM.png)
![aws-core-infrastructures](https://cl.ly/97b50a/Image%202019-03-12%20at%202.03.46%20PM.png)
![aws-cloud-computing](https://cl.ly/bf5a71/Image%202019-03-12%20at%202.04.05%20PM.png)
![aws-foundation-services](https://cl.ly/64db6b/Image%202019-03-12%20at%202.04.23%20PM.png)
![aws-platform-services](https://cl.ly/abdc5d/Image%202019-03-12%20at%202.04.39%20PM.png)
![global-infrastructure](https://cl.ly/feb726/Image%202019-03-12%20at%202.57.23%20PM.png)

## AWS Foundational Services

#### EC2
![aws-ec2](https://cl.ly/921b5c/Image%202019-03-13%20at%209.33.49%20AM.png)
![ec2-facts](https://cl.ly/6be661/Image%202019-03-13%20at%209.34.07%20AM.png)
![launch-ec2](https://cl.ly/07ca96/Image%202019-03-13%20at%209.34.21%20AM.png)
![ec2-storage](https://cl.ly/18ff7e/Image%202019-03-13%20at%209.56.07%20AM.png)
![reboot-stop-terminate](https://cl.ly/6256f0/Image%202019-03-13%20at%209.56.26%20AM.png)

#### AMI
![ami-types](https://cl.ly/2ae65b/Image%202019-03-13%20at%209.36.40%20AM.png)
![ami-details](https://cl.ly/f9f2f9/Image%202019-03-13%20at%209.34.59%20AM.png)
![instances-ami](https://cl.ly/dcb228/Image%202019-03-13%20at%209.35.26%20AM.png)
![instance-lifecycle](https://cl.ly/70a08d/Image%202019-03-13%20at%209.36.53%20AM.png)
![diagram](https://cl.ly/8ea00d/Image%202019-03-13%20at%209.35.43%20AM.png)

#### Instance Store & EBS
![stores-vs-ebs](https://cl.ly/ba8dbf/Image%202019-03-13%20at%209.36.16%20AM.png)
![aws-marketplace](https://cl.ly/9bc827/Image%202019-03-13%20at%209.37.27%20AM.png)

#### Choosing EC2 Instance
![choosing-ec2](https://cl.ly/5eed63/Image%202019-03-13%20at%209.37.52%20AM.png)
![ec2-instance](https://cl.ly/8a406b/Image%202019-03-13%20at%209.38.16%20AM.png)
![processor-tech](https://cl.ly/12e3b4/Image%202019-03-13%20at%209.38.51%20AM.png)
![generation-instances](https://cl.ly/a90760/Image%202019-03-13%20at%209.39.07%20AM.png)
![ec2-purchasing-options](https://cl.ly/790a99/Image%202019-03-13%20at%209.41.07%20AM.png)

#### Instance Metadata
![metdata](https://cl.ly/adcc97/Image%202019-03-13%20at%209.39.42%20AM.png)
![retrieving-metadata](https://cl.ly/42daf2/Image%202019-03-13%20at%209.40.02%20AM.png)
![adding-user-data](https://cl.ly/071ac8/Image%202019-03-13%20at%209.40.17%20AM.png)
![userdata-example](https://cl.ly/3cf7c0/Image%202019-03-13%20at%209.40.40%20AM.png)

## AWS S3 (Simple Storage Service)
![aws-s3](https://cl.ly/518cf3/Image%202019-03-13%20at%209.44.18%20AM.png)
![facts](https://cl.ly/317248/Image%202019-03-13%20at%209.44.27%20AM.png)
![common-use-scenarios](https://cl.ly/aaf0d0/Image%202019-03-13%20at%209.44.52%20AM.png)
![aws-s3-pricing](https://cl.ly/91c02b/Image%202019-03-13%20at%209.45.10%20AM.png)
![aws-s3-concepts](https://cl.ly/ba9c12/Image%202019-03-13%20at%209.45.29%20AM.png)
![s3-buckets](https://cl.ly/8cbc2c/Image%202019-03-13%20at%209.45.45%20AM.png)
![object-keys](https://cl.ly/fdb252/Image%202019-03-13%20at%209.46.03%20AM.png)
![s3-security](https://cl.ly/75507f/Image%202019-03-13%20at%209.46.19%20AM.png)
![s3-versioning](https://cl.ly/862440/Image%202019-03-13%20at%209.46.47%20AM.png)
![s3-classes](https://cl.ly/ebb08f/Image%202019-03-13%20at%209.47.03%20AM.png)
![s3-lifecycle](https://cl.ly/a191fe/Image%202019-03-13%20at%209.47.25%20AM.png)
![s3-glacier](https://cl.ly/632ed6/Image%202019-03-13%20at%209.47.46%20AM.png)
![soundcloud-case-study](https://cl.ly/eefc79/Image%202019-03-13%20at%209.48.06%20AM.png)

## AWS EBS (Elastic Block Store)
![ebs](https://cl.ly/47638f/Image%202019-03-13%20at%209.53.42%20AM.png)
![ebs-lifecycle](https://cl.ly/23e54f/Image%202019-03-13%20at%209.54.07%20AM.png)
![ebs-facts](https://cl.ly/302ff2/Image%202019-03-13%20at%209.54.20%20AM.png)
![ebs-use-case](https://cl.ly/915a51/Image%202019-03-13%20at%209.54.39%20AM.png)
![ebs-pricing](https://cl.ly/6803e0/Image%202019-03-13%20at%209.55.00%20AM.png)
![ebs-scope](https://cl.ly/51922e/Image%202019-03-13%20at%209.55.13%20AM.png)
![ebs-vs-s3](https://cl.ly/96d43b/Image%202019-03-13%20at%209.55.35%20AM.png)

## AWS Networking
![aws-vpc](https://cl.ly/327645/Image%202019-03-13%20at%209.57.02%20AM.png)
![vpcs-subnets](https://cl.ly/ef5bd9/Image%202019-03-13%20at%209.57.15%20AM.png)
![vpc-example](https://cl.ly/08006c/Image%202019-03-13%20at%209.57.31%20AM.png)
![vpc-security](https://cl.ly/03b628/Image%202019-03-13%20at%209.57.50%20AM.png)
![vpn-connections](https://cl.ly/be76b6/Image%202019-03-13%20at%209.58.03%20AM.png)

## AWS Security
![shared-responsibility](https://cl.ly/42043a/Image%202019-03-13%20at%2010.07.05%20AM.png)
![physical-security](https://cl.ly/ec5a3d/Image%202019-03-13%20at%2010.07.41%20AM.png)
![hardware-software-network](https://cl.ly/11f9c1/Image%202019-03-13%20at%2010.08.10%20AM.png)
![aws-security-credentials](https://cl.ly/b0c0e7/Image%202019-03-13%20at%2010.08.32%20AM.png)
![ssl-tls](https://cl.ly/1df936/Image%202019-03-13%20at%2010.08.49%20AM.png)
![security-groups](https://cl.ly/2cce9a/Image%202019-03-13%20at%2010.09.13%20AM.png)
![vpc](https://cl.ly/d64a8d/Image%202019-03-13%20at%2010.09.34%20AM.png)

#### IAM Policy
![iam](https://cl.ly/c1a534/Image%202019-03-13%20at%2010.09.51%20AM.png)
![iam-auth](https://cl.ly/e72da0/Image%202019-03-13%20at%2010.10.05%20AM.png)
![authentication](https://cl.ly/e45903/Image%202019-03-13%20at%2010.10.25%20AM.png)
![iam-groups](https://cl.ly/ca7052/Image%202019-03-13%20at%2010.10.40%20AM.png)
![iam-policy](https://cl.ly/086e8c/Image%202019-03-13%20at%2010.10.55%20AM.png)
![example-iam-policy](https://cl.ly/a10400/Image%202019-03-13%20at%2010.11.11%20AM.png)
![iam-policy-assignment](https://cl.ly/878214/Image%202019-03-13%20at%2010.11.57%20AM.png)
![application-access](https://cl.ly/46f230/Image%202019-03-13%20at%2010.12.19%20AM.png)
![example-environment](https://cl.ly/d4c333/Image%202019-03-13%20at%2010.12.41%20AM.png)
![assume-role](https://cl.ly/d5ecb7/Image%202019-03-13%20at%2010.13.13%20AM.png)
![temporary-credentials](https://cl.ly/25003e/Image%202019-03-13%20at%2010.13.42%20AM.png)
![best-practices](https://cl.ly/adab91/Image%202019-03-13%20at%2010.14.43%20AM.png)
![best-practices-2](https://cl.ly/c6b30e/Image%202019-03-13%20at%2010.15.02%20AM.png)
![aws-resource-based-policies](https://cl.ly/c5fc50/Image%202019-03-13%20at%2010.15.20%20AM.png)

## AWS Database
![data-storage-considerations](https://cl.ly/29aa6d/Image%202019-03-13%20at%2010.16.34%20AM.png)
![sql-vs-nosql](https://cl.ly/34c253/Image%202019-03-13%20at%2010.17.09%20AM.png)
![aws-managed-database-services](https://cl.ly/885937/Image%202019-03-13%20at%2010.17.23%20AM.png)
![aws-rds](https://cl.ly/7801c1/Image%202019-03-13%20at%2010.17.52%20AM.png)
![aws-rds-2](https://cl.ly/e6c575/Image%202019-03-13%20at%2010.18.08%20AM.png)
![db-instances](https://cl.ly/e35e89/Image%202019-03-13%20at%2010.18.28%20AM.png)
![aws-rds-backup](https://cl.ly/a2cf4d/Image%202019-03-13%20at%2010.18.50%20AM.png)
![rds-cross-region-backup](https://cl.ly/b45c7e/Image%202019-03-13%20at%2010.19.09%20AM.png)
![rds-security](https://cl.ly/7c9b89/Image%202019-03-13%20at%2010.19.27%20AM.png)
![rds-security-2](https://cl.ly/7486c8/Image%202019-03-13%20at%2010.19.46%20AM.png)
![rds-architecture](https://cl.ly/217197/Image%202019-03-13%20at%2010.20.03%20AM.png)
![rds-architecture-2](https://cl.ly/cc39e5/Image%202019-03-13%20at%2010.21.03%20AM.png)
![multi-az-rds-deployment](https://cl.ly/792647/Image%202019-03-13%20at%2010.20.32%20AM.png)
![db-parameters-option-groups](https://cl.ly/79d7ac/Image%202019-03-13%20at%2010.21.37%20AM.png)
![rds-best-practices](https://cl.ly/a996a1/Image%202019-03-13%20at%2010.22.02%20AM.png)
![rds-best-practices-2](https://cl.ly/a87567/Image%202019-03-13%20at%2010.22.29%20AM.png)
![aws-dynamo-db](https://cl.ly/a12166/Image%202019-03-13%20at%2010.22.48%20AM.png)
![dynamo-db-data-model](https://cl.ly/258856/Image%202019-03-13%20at%2010.23.10%20AM.png)
![dynamo-db-primary-keys](https://cl.ly/860d05/Image%202019-03-13%20at%2010.23.38%20AM.png)
![dynamo-db-secondary-keys](https://cl.ly/62fa02/Image%202019-03-13%20at%2010.24.03%20AM.png)
![provisioned-throughput](https://cl.ly/403a9c/Image%202019-03-13%20at%2010.24.30%20AM.png)
![supported-operations-query](https://cl.ly/c6ec88/Image%202019-03-13%20at%2010.24.50%20AM.png)
![supported-operations-scan](https://cl.ly/cc2aef/Image%202019-03-13%20at%2010.25.24%20AM.png)
![rds-vs-dynamo](https://cl.ly/ad545d/Image%202019-03-13%20at%2010.25.45%20AM.png)
![database-considerations](https://cl.ly/b5f154/Image%202019-03-13%20at%2010.26.00%20AM.png)

## AWS Elasticity and Management Tools
![triad](https://cl.ly/3822e4/Image%202019-03-13%20at%2010.27.53%20AM.png)
![autoscaling](https://cl.ly/0fca23/Image%202019-03-13%20at%2010.28.16%20AM.png)
![autoscaling-benefits](https://cl.ly/11e07e/Image%202019-03-13%20at%2010.28.36%20AM.png)
![autoscaling-core-concepts](https://cl.ly/054a30/Image%202019-03-13%20at%2010.28.58%20AM.png)
![launch-configuration](https://cl.ly/7ebf8b/Image%202019-03-13%20at%2010.29.21%20AM.png)
![autoscaling-groups](https://cl.ly/515a47/Image%202019-03-13%20at%2010.29.50%20AM.png)
![autoscaling-lifecycle](https://cl.ly/fb327c/Image%202019-03-13%20at%2010.30.11%20AM.png)
![elastic-load-balancing](https://cl.ly/669703/Image%202019-03-13%20at%2010.30.35%20AM.png)
![elb-how-it-works](https://cl.ly/d36d05/Image%202019-03-13%20at%2010.31.08%20AM.png)
![elb-example](https://cl.ly/39b399/Image%202019-03-13%20at%2010.31.23%20AM.png)
![elb-types](https://cl.ly/330f10/Image%202019-03-13%20at%2010.31.41%20AM.png)
![aws-cloudwatch](https://cl.ly/4651e4/Image%202019-03-13%20at%2010.31.59%20AM.png)
![aws-cloudwatch-facts](https://cl.ly/f586f0/Image%202019-03-13%20at%2010.32.13%20AM.png)
![aws-cloudwatch-architecture](https://cl.ly/856349/Image%202019-03-13%20at%2010.32.36%20AM.png)
![aws-trusted-advisor](https://cl.ly/f25867/Image%202019-03-13%20at%2010.33.18%20AM.png)
![trusted-advisor-cost-optimization](https://cl.ly/d0f09c/Image%202019-03-13%20at%2010.33.41%20AM.png)
![trusted-advisor-security](https://cl.ly/a853d5/Image%202019-03-13%20at%2010.34.09%20AM.png)
![trusted-advisor-fault-tolerance](https://cl.ly/e600bd/Image%202019-03-13%20at%2010.34.37%20AM.png)
![trusted-advisor-performance](https://cl.ly/dd6dad/Image%202019-03-13%20at%2010.35.08%20AM.png)

</details>

<details>
<summary>Google Cloud Platform (GCP)</summary>

## Introduction

![major-players](https://cl.ly/3807ee/Image%202019-03-17%20at%207.40.05%20PM.png)
![paas-vs-iaas](https://cl.ly/7ce270/Image%202019-03-17%20at%207.41.37%20PM.png)

![iaas](https://cl.ly/2bd18e/Image%202019-03-17%20at%207.42.13%20PM.png)
![paas](https://cl.ly/f22997/Image%202019-03-17%20at%207.42.31%20PM.png)

## Cloud Compute Engine
![compute-engine](https://cl.ly/e6b537/Image%202019-03-17%20at%207.44.31%20PM.png)
![zones-regions](https://cl.ly/1c8804/Image%202019-03-17%20at%207.44.51%20PM.png)
![different-machine-types](https://cl.ly/f1ee6c/Image%202019-03-17%20at%207.45.25%20PM.png)

## Storage Solutions
![storage-options](https://cl.ly/9819e9/Image%202019-03-17%20at%207.48.27%20PM.png)
![cloud-storage](https://cl.ly/eae88d/Image%202019-03-17%20at%207.48.49%20PM.png)
![cloud-storage-2](https://cl.ly/8a47ef/Image%202019-03-17%20at%207.49.06%20PM.png)
![cloud-sql](https://cl.ly/4de23d/Image%202019-03-17%20at%207.49.49%20PM.png)
![bigtable](https://cl.ly/9f08f9/Image%202019-03-17%20at%207.50.27%20PM.png)
![big-query](https://cl.ly/da559c/Image%202019-03-17%20at%207.57.44%20PM.png)

## IAM and Billing
![iam](https://cl.ly/717156/Image%202019-03-17%20at%207.53.33%20PM.png)
![member-types](https://cl.ly/8b4f43/Image%202019-03-17%20at%207.53.55%20PM.png)
![roles-and-permission](https://cl.ly/4f5555/Image%202019-03-17%20at%207.54.27%20PM.png)
![resource-hierarchy](https://cl.ly/27fafe/Image%202019-03-17%20at%207.55.19%20PM.png)
![iam-summary](https://cl.ly/ee21bd/Image%202019-03-17%20at%207.56.04%20PM.png)

## Cloud Datalab
![datalab](https://cl.ly/467a08/Image%202019-03-17%20at%208.02.18%20PM.png)
![datalab-example](https://cl.ly/7dd4b3/Image%202019-03-17%20at%208.02.38%20PM.png)
![data-studio](https://cl.ly/d3fb6d/Image%202019-03-17%20at%208.03.30%20PM.png)
![data-studio-2](https://cl.ly/0d5fff/Image%202019-03-17%20at%208.03.56%20PM.png)
![pub-sub](https://cl.ly/212173/Image%202019-03-17%20at%208.04.46%20PM.png)
![data-flow](https://cl.ly/083ae5/Image%202019-03-17%20at%208.08.07%20PM.png)
![cloud-data-flow-architecture](https://cl.ly/339404/Image%202019-03-17%20at%208.08.24%20PM.png)
![gcp-stackdriver](https://cl.ly/ce3d88/Image%202019-03-17%20at%208.09.59%20PM.png)

</details>

## Tools

<details>
<summary>Github</summary>

</details>

## Other 

<details>
<summary>Blockchain Fundamentals</summary>

## Blockchain
![what-is-blockchain](https://cl.ly/2e2e1b/Image%202019-03-06%20at%208.47.50%20PM.png)
![blockchain-details](https://cl.ly/da9eb2/Image%202019-03-06%20at%208.48.36%20PM.png)
![3-key-areas-of-blockchain](https://cl.ly/087993/Image%202019-03-06%20at%2010.08.55%20PM.png)
![merkle-tree](https://cl.ly/c21948/Image%202019-03-06%20at%2010.17.40%20PM.png)

## Bitcoin
![role-of-a-bitcoin-miner](https://cl.ly/eec701/Image%202019-03-06%20at%209.06.58%20PM.png)
![4-components-of-bitcoin](https://cl.ly/17824b/Image%202019-03-06%20at%2010.02.27%20PM.png)
![bitcoin-lifecycle](https://cl.ly/995013/Image%202019-03-06%20at%2010.03.59%20PM.png)
![bitcoin-peer-to-peer](https://cl.ly/5ae8b7/Image%202019-03-06%20at%2010.07.48%20PM.png)

## Cryptocurrency & Smart Contracts
![crypto](https://cl.ly/b2b390/Image%202019-03-06%20at%2010.09.29%20PM.png)
![smart-contract](https://cl.ly/9b9c5d/Image%202019-03-06%20at%2010.11.11%20PM.png)

</details>