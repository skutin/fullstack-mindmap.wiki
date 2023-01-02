
## The Open Systems Interconnection model (OSI)

Note: OSI layers are convenient names for certain kinds of behaviours in networking, they are not fit right in the real world.

- Host layers:
	- Layer 7. **application** (HTTP, FTP, POP3, WebSocket)
	- Layer 6. **presentation** (ASCII, EBCDIC)
	- Layer 5. **session** (RPC, SCP)
	- Layer 4. **transport** (TCP, UDP, SCTP, PORTS)
- Media layers:
	- Layer 3. **network** (IPv4, IPv6, IPsec)
	- Layer 2. **data-link** (PPP, DSL, ARP, network card)
	- Layer 1. **physical** (Coaxial cable, Fiber-optic communication(optical fiber), Radio waves(wireless))

### General terms

The **Internet protocol suite** is the conceptual model and set of communications protocols used in the Internet and similar computer networks. It is commonly known as **TCP/IP** because the foundational protocols in the suite are the **Transmission Control Protocol (TCP)** and the **Internet Protocol (IP)**

**Ethernet** is a family of wired computer networking technologies commonly used in local area networks (**LAN**), metropolitan area networks (**MAN**) and wide area networks (**WAN**).

**Routing** is the process of selecting a path for traffic in a network or between or across multiple networks.

**Iptables** is a user-space utility program that allows a system administrator to configure the IP packet filter rules of the Linux kernel firewall.

**URI (Uniform Resource Identifier) structure:**
`URI = scheme:[//authority]path[?query][#fragment]`

**URL** (Uniform Resource Locator) is a URI that specifies the means of acting upon or obtaining the representation of a resource,
**URN** (Uniform Resource Name) is a URI that identifies a resource by name in a particular namespace.

**Protocol** is a set of rules and standards that basically define a language that devices can use to communicate. There are a great number of protocols in use extensively in networking, and they are often implemented in different layers.

**Port** - is an address on a single machine that can be tied to a specific piece of software. It is not a physical interface or location, but it allows your server to be able to communicate using more than one application.

**Firewall** is a program that decides whether traffic coming into a server or going out should be allowed. A firewall usually works by creating rules for which type of traffic is acceptable on which ports. Generally, firewalls block ports that are not used by a specific application on a server.

**NAT** stands for network address translation. It is a way to translate requests that are incoming into a routing server to the relevant devices or servers that it knows about in the LAN. This is usually implemented in physical LANs as a way to route requests through one IP address to the necessary backend servers.

**VPN** stands for virtual private network. It is a means of connecting separate LANs through the internet, while maintaining privacy. This is used as a means of connecting remote systems as if they were on a local network, often for security reasons.

#### IEEE 802

**IEEE 802** is a family of Institute of Electrical and Electronics Engineers (IEEE) standards for local area networks (**LAN**), personal area network (**PAN**), and metropolitan area networks (**MAN**).

The services and protocols specified in IEEE 802 map to the lower two layers (data link and physical) of the seven-layer Open Systems Interconnection (OSI) networking reference model. IEEE 802 divides the OSI data link layer into two sub-layers: logical link control (LLC) and medium access control (MAC), as follows:

- Data link layer
	- LLC (logical link control) sublayer
	- MAC (medium access control) sublayer
- Physical layer

The most widely used of these standards are for the Ethernet family, Token Ring, wireless network protocols (including Wi-Fi), and bridging protocols.

**IEEE 802.2** defines **logical link control (LLC)** as the upper portion of the data link layer.

Conversely, the **LLC** uses the services of the **media access control (MAC)**, which is dependent on the specific transmission medium (Ethernet, Token Ring, FDDI, 802.11, etc.).

In **IEEE 802 LAN/MAN standards**, the **medium access control (MAC)** sublayer is the layer that controls the hardware responsible for interaction with the wired, optical or wireless transmission medium. The MAC sublayer and the logical link control (LLC) sublayer together make up the data link layer. Within the data link layer, the LLC provides flow control and multiplexing for the logical link (i.e. EtherType, 802.1Q VLAN tag etc), while the MAC provides flow control and multiplexing for the transmission medium.

### Layer 1. Physical
The physical layer defines the means of transmitting raw bits over a physical data link connecting network nodes.

#### Transmission modes:
 - **simplex** communication is a communication channel that sends information in one direction only.
 - **half-duplex** (HDX) system provides communication in both directions, but only one direction at a time, not simultaneously in both directions.
 - **full-duplex** (FDX) system allows communication in both directions, and, unlike half-duplex, allows this to happen simultaneously.

### Layer 2. Data link

**Protocols examples:**
- Tunnels:
	- IPSec (Protocol 50 and 51) - Internet Protocol Security
	- L2TP (Protocol 115) (Layer 2 Tunneling Protocol) - support virtual private networks (VPNs)
- PPP (Point-to-Point Protocol):
	- PPPoE - Point-to-Point Protocol over Ethernet
	- PPPoA - Point-to-Point Protocol over ATM
- IEEE 802.11 - wireless LAN (Wi-Fi)
- IEEE 802.16 - WiMax
- DSL - Digital subscriber line
- ARP - Address Resolution Protocol
- and most forms of serial communication e.g. USB, PCI Express.

#### Transmissions

**Unicast** is a one-to-one transmission from one point in the network to another point; that is, one sender and one receiver, each identified by a network address.

**Unknown-unicast** traffic happens when a switch receives unicast traffic intended to be delivered to a destination that is not in its forwarding information base. In this case the switch marks the frame for flooding and sends it to all forwarding ports within the respective VLAN. Forwarding this type of traffic can create unnecessary traffic that leads to poor network performance or even a complete loss of network service. This flooding of packets is known as a traffic storm.

**Multicast** traffic allows a host to contact a subset of hosts or devices joined into a group. This causes the message to be broadcast when no group management mechanism is present.[5] Flooding BUM frames is required in transparent bridging and in a data center context this does not scale well causing poor performance.

**Broadcast** traffic is used to transmit a message to any reachable destination in the network without the need to know any information about the receiving party. When broadcast traffic is received by a network switch it is replicated to all ports within the respective VLAN except the one from which the traffic comes from.

### Layer 3. Network
**IP (Internet Protocol)** is the principal communications protocol in the Internet protocol suite for relaying datagrams across network boundaries. Its routing function enables internetworking, and essentially establishes the Internet.

**IPv4** - the first major version of IP, is the dominant protocol of the Internet.
**IPv6** - successor of IPv4.

**IPsec (Internet Protocol Security)** is a secure network protocol suite that authenticates and encrypts the packets of data to provide secure encrypted communication between two computers over an Internet Protocol network. It is used in virtual private networks (VPNs).

### Layer 4. Transport
**Protocols examples:**
- TCP - Transmission Control Protocol
- UDP - User Datagram Protocol
- SCTP - Stream Control Transmission Protocol

**Multiplexing** is a method by which multiple analog or digital signals are combined into one signal.

### Layer 5. Session

**Services:**
- Authentication
- Authorization
- Session restoration (checkpointing and recovery)

**Protocols examples:**
- NetBIOS: Network Basic Input Output System
- PPTP: Point-to-Point Tunneling Protocol
- RPC: Remote Procedure Call Protocol
- RTCP: Real-time Transport Control Protocol
- SMPP: Short Message Peer-to-Peer
- SCP: Session Control Protocol
- SOCKS: the SOCKS internet protocol

### Layer 6. Presentation

**Services:**
- Data conversion
- Character code translation
- Compression
- Encryption and Decryption
- Serialization

**Protocols examples:**
- XDR - eXternal Data Representation
- TLS/SSL - Transport Layer Security (TLS), the successor of the now-deprecated Secure Sockets Layer (SSL).

TLS and SSL do not fit neatly into any single layer of the OSI model or the TCP/IP model. TLS runs "on top of some reliable transport protocol (e.g., TCP), which would imply that it is above the transport layer. It serves encryption to higher layers, which is normally the function of the presentation.

### Layer 7. Application

**Protocols examples:**
- HTTP(S) - HyperText Transfer Protocol (Secure)
- DNS - Domain Name System
- DHCP (DHCPv6) - Dynamic Host Configuration Protocol
- File transfer protocols (FTP, TFTP, SFTP, FTPS, WebDAV, etc)
- Email protocols:
	- SMTP - Simple Mail Transfer Protocol
	- POP3 - Post Office Protocol Version 3
	- IMAP4 - Internet Message Access Protocol
- Remote access protocols:
	- rlogin - remote login
	- Telnet - teletype network
	- SSH - Secure Shell
	- RDP - Remote Desktop Protocol
- MIME (S-MIME) - Multipurpose Internet Mail Extensions, Secure MIME
- SMB - Server Message Block
- BitTorrent
- Bitcoin
- Skype

#### DNS

Domain Name System is one of the two principal namespaces of the Internet. The most important function of DNS servers is the translation (resolution) of human-memorable domain names and hostnames into the corresponding numeric Internet Protocol (IP) addresses.

#### DHCP

The Dynamic Host Configuration Protocol (DHCP) is a network management protocol used on Internet Protocol (IP) networks for automatically assigning IP addresses and other communication parameters to devices connected to the network using a client–server architecture.

#### TTL
Time to live (TTL) refers to the amount of time or "hops" that a packet is set to exist inside a network before being discarded by a router. TTL is also used in other contexts including CDN caching and DNS caching.

#### HTTP

**HTTP request structure:**
- Starting line (Method + URI + Version)
- Headers (User-Agent, Cookie, etc)
- Message body (optional)

**HTTP response structure:**
- Status line (Status code and Reason message)
- Headers (Content-Type, Set-Cookie, etc)
- Message body (optional)

**Status codes:**
- **1XX** - Informational
- **2XX** - Successful
- **3XX** - Redirection
- **4XX** - Client Error
- **5XX** - Server Error

**HTTP methods:** GET, HEAD, POST, PUT, DELETE, CONNECT, OPTIONS, TRACE, PATCH

**HTTPS (HyperText Transfer Protocol Secure):** extension of the HTTP, used for secure communication.
HTTPS is also referred to as **HTTP over TLS**, or **HTTP over SSL**.

**HTTP range requests** allow to send only a portion of an HTTP message from a server to a client. Partial requests are useful for large media or downloading files with pause and resume functions, for example.

**HTTP/2** is a first new version of HTTP since HTTP/1.1:
- Maintains high-level compatibility with HTTP/1.1
- Decreases latency to improve page load speed in web browsers by considering:
  - data compression of HTTP headers
  - HTTP/2 Server Push
  - pipelining of requests
  - fixing the head-of-line blocking problem in HTTP 1.x
  - multiplexing multiple requests over a single TCP connection
- Supports common existing use cases of HTTP, such as desktop web browsers, mobile web browsers, web APIs, web servers at various scales, proxy servers, reverse proxy servers, firewalls, and content delivery networks.

#### WebSocket
WebSocket is a computer communications protocol, providing full-duplex communication channels over a single TCP connection.

WebSocket is distinct from HTTP. Both protocols are located at layer 7 in the OSI model and depend on TCP at layer 4. Although they are different, RFC 6455 states that WebSocket "is designed to work over HTTP ports 443 and 80 as well as to support HTTP proxies and intermediaries," thus making it compatible with HTTP. To achieve compatibility, the WebSocket handshake uses the HTTP Upgrade header to change from the HTTP protocol to the WebSocket protocol.

The WebSocket protocol enables interaction between a web browser (or other client application) and a web server with lower overhead than half-duplex alternatives such as HTTP polling, facilitating real-time data transfer from and to the server.

#### WebRTC
WebRTC (Web Real-Time Communication) is a free, open-source project providing web browsers and mobile applications with real-time communication (RTC) via simple application programming interfaces (APIs). It allows audio and video communication to work inside web pages by allowing direct peer-to-peer communication, eliminating the need to install plugins or download native apps.

#### Proxy
Proxy server is a server application that acts as an intermediary between a client requesting a resource and the server providing that resource.

Different types of proxies (forwarding, reverse etc.) are used for different purposes: load-balancing, authentication, decryption, caching, spoon feeding, security, monitoring, filtering, etc.

**CDN** - Content delivery network or Content distribution network is a geographically distributed network of proxy servers and their data centers. The goal is to provide high availability and performance by distributing the service spatially relative to end users.


## Information security
**HTTP Security Headers:**
 - `Content-Security-Policy` (CSP)
 - `Strict-Transport-Security` (HSTS)
 - `Referrer-Policy`
 - `Public-Key-Pins`

#### Top web vulnerabilities
 - Cross Site Scripting (XSS)
 - Cross Site Request Forgery (CSRF)
 - Security Misconfiguration
 - Injection flaws, such as SQL, NoSQL, OS, and LDAP injection, occur when untrusted data is sent to an interpreter as part of a command or query.
 - Insecure Direct Object References
 - Broken Authentication
 - Broken Access Control
 - Sensitive Data Exposure
 - XML External Entities (XXE)
 