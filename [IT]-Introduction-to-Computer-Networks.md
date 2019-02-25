## 1. Overview and Benefits of Computer Networks 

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

## 2. How Computer Networks Work

#### Network Protocols
* Computers communicate with each other with **protocols**.
* Protocols - Rules governing how machines exchange data with one (Phone call, Driving car)
* Physical Protocols - Medium (Wiring), connections (Port), and signal (Voltage level on wire)
* Logical Protocols - Software controlling how and when data is transferred to computers
* Networks depend on many different type of protocols in order to work properly (HTTP, POP3, SMTP, IMAP, FTP).

#### The Open Systems Interconnection (OSI) Model
* A Conceptual Framework showing us how data moves through networks
* It is not implemented in the real world, rather **TCP/IP** is.
* Breaks down complex task of network communications into 7 layers
    * Upper (Host) Layers
         * Handled by host computer and performs application functions (data formatting, encryption, connection management))
    * Lower (Media) Layers
         * Provide **network-specific** functions (routing, addressing, flow control)
![OSI Model](https://cl.ly/02baea2d4977/Image%202019-02-25%20at%2012.36.07%20PM.png)
* PDNTSPA - Please Do Not Throw Sausage Pizza Away

#### OSI Communication
![OSI Communication](https://cl.ly/e6f3eeec898e/Image%202019-02-25%20at%2012.37.58%20PM.png)

#### OSI Model Benefits
* Reduces Complexity - Breaks network communication into smaller parts
* Standardizes Interfaces
* Facilitates Modular Engineering - Allows network hardware & software to communicate with one another
* Ensures Interoperable Technology - Prevents changes in 1 layer from affecting other layers

#### TCP/IP Model
* TCP/IP Suite is the most common used protocol suite in networking.
* The protocol suite in which the internet was built.
* The standard for computer networking
![TCP/IP Model](https://cl.ly/431b791ee3f0/Image%202019-02-25%20at%2012.42.24%20PM.png)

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

## 3. Network Topologies 
* Topology - The way in which constituent parts are interrelated or arranged

#### Local Area Network (LANs)
* A collection of computers and other networked devices that fit within the scope of a single physical network
     * Usually restricted to a particular geographic region
     * Office building, home office, classroom
