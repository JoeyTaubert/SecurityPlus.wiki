# Ch.17 - Secure Protocols
Protocols act as a common language, which allows components to communicate successfully.

* **Domain Name System Security Extensions** (DNSSEC) (53/tcp)
<br>A set of extensions to the DNS protocol that uses cryptography to enable origin authentication, authenticated denial of existence, and data integrity.

* **Secure Shell** (SSH) (22/tcp)
<br>Encrypted remote terminal connection program. Uses asymmetric encryption, but relies on an independent source of trust.

* **Secure/Multipurpose Internet Mail Extensions** (S/MIME)
<br>MIME is a standard for transmitting binary data via e-mail. S/MIME adds public key encryption and signing of MIME data in e-mails. Provides authentication, message integrity, and nonrepudiation.  

* **Secure Real-Time Transport Protocol** (SRTP)
<br>Network protocol for securely delivering audio and video over IP. Uses cryptography to provide encryption, message authentication and integrity, and replay protection to real-time transport protocol (RTP) data. 

* **Lightweight Directory Access Protocol over SSL** (LDAPS) (636/tcp, 3269/tcp)
<br>Utilizes a certificate from a trusted CA to enable use of SSL/TLS to create a secure tunnel to exchange directory services information.

* **File Transfer Protocol, Secure** (FTPS) (989/tcp, 990/tcp)
<br>Implementation of FTP over a TLS channel. FTP handles contents of files, but also usernames and passwords.

* **SSH File Transfer Protocol** (SFTP) (22/tcp)
<br>Use of FTP over an SSH channel.

* **Simple Network Management Protocol, Version 3** (SNMPv3) (161/udp, 162/udp)
<br>Standard for managing and monitoring devices on IP-based networks. 

* **Hypertext Transfer Protocol over SSL/TLS** (HTTPS) (443/tcp)
<br>Enables transmission of HTTP traffic over a TLS channel. Offers confidentiality and integrity.

* **Post Office Protocol/Internet Message Access Protocol** (POP3/IMAP4) (110/tcp, 995/tcp (secure)) (143/tcp, 993/tcp (secure))
<br>POP allows a client to download mail to the local machine. IMAP expands on this by allowing clients to retrieve email to multiple devices. 

* **Simple Mail Transfer Protocol** (SMTP) (25/tcp, 587/tcp, 465/tcp (secure))
<br>Typically used for clients to transmit emails to the mail (relay) server. Port 25 is used between servers, port 587 and port 465 are used when a client is involved.

## IPSec
A suite of protocols for securely exchanging packets at the network layer. Provides services such as access control, connectionless integrity, traffic-flow confidentiality, rejection of replayed packets, data encryption, and data origin authentication. Can be used in transport or tunnel (see below). Has three modes of connection: host-to-server, server-to-server, and host-to-host. Also utilizes security associations (SAs) to describe a unidirectional combination of a specific algorithm and key selection. IKE establishes the SAs.

* **Authentication Header/Encapsulated Security Payload** (AH/ESP)
<br>Can be used separately or in combination. AH is added to the IP datagram to provide integrity and authenticity of the data's origin. ESP provides security for the higher-level portion of the packet only, providing confidentiality. 

* **Transport/Tunnel**
<br>Transport mode encrypts only the data portion of a packet, which would allow an attacker to see the original IP header. Tunnel mode will encrypt the source and destination IPs along with the data. However, this can only be used between IPSec servers or routers.

## Use Cases
Use cases for protocols depend on the communication needs. 

* **Voice and Video**
<br>Frequent streaming of media or VoIP information should utilize SRTP. 

* **Time Synchronization**
<br>NTP is the standard protocol for time synchronization on a network. (123/udp)

* **E-mail and Web**
<br>HTTPS should be used for secure web communication. S/MIME is the standard for secure email.

* **File Transfer**
<br>SFTP or FTPS can be used to transfer files securely.

* **Directory Services**
<br>LDAPS is the standard for secured transmission of directory services information.

* **Remote Access**
<br>Networking equipment generally utilizes SSH for remote access. Servers and other host connections should use IPSec or a VPN.

* **Domain Name Resolution**
<br>DNSSEC is the best option, although it is not widely deployed yet.

* **Routing and Switching**
<br>Managing data associated with networking should use SNMPv3.

* **Network Address Allocation**
<br>SNMPv3 can be used to manage dataflows of DHCP information.

* **Subscription Services**
<br>Managing data elements by node can be achieved with LDAP/LDAPS.

# Ch.18 - Host and Application Security
## Endpoint Protection
The concept of extending the security perimeter to the devices that are connecting to the network.

* **Antivirus**
<br>A product designed to identify and remove malicious programs, macros, and files. There are two main types of antivirus scanning:
* Signature-Based Scanning - Utilizes a large dictionary of signatures of known malicious files. Compares these against files on the endpoint to determine if a file is malicious.
* Heuristic Scanning/Analysis - Utilizes a weight-based or rule-based system to identify a anomalous activity on a system. In weight-based, the AV will rate any suspicious activity, and if it exceeded a predefined threshold, it is treated as malicious. Rule-based methods will compare activity against predefined rules, and if the suspicious activity matches any of these rules, it is treated as malicious.

* **Anti-Malware**
<br>Malware is a different threat than a virus, however the defenses are the same. This is why it is generally bundled into antivirus software.

* **Endpoint Detection and Response** (EDR)
<br>An integrated solution that combines antivirus, anti-malware, software patching, firewall, and DLP solutions. As it relates to a centralized management platform, this is called unified endpoint management (UEM).

* **Data Loss Prevention** (DLP)
<br>A solution used to prevent sensitive data from leaving the network without notice. Endpoints will generally report file activity to a centralized server, which can be used to monitor activity on sensitive data. 

* **Next-Generation Firewall** (NGFW)
<br>A firewall that utilizes rulesets that go beyond source and destination IP address. Inspects the actual traffic, and the content of that traffic, to compare against a ruleset. The challenge with rulesets in any product is the diligence required to update.

* **Host-Based Intrusion Detection System** (HIDS)
<br>Used to detect undesired network traffic moving to and from the host. HIDSs can be more specific in identifying real threats to the system, while ignoring non-threats. However, it does not take any action.

* **Host-Based Intrusion Prevention System** (HIPS)
<br>A HIDS with additional components that would permit automatic response to a detected threat. Could range from dropping a packet to killing a connection. 

* **Host-Based Firewall**
<br>A software firewall on the host OS that examines a combination of IP addresses and port numbers to determine if a packet should be blocked or allowed.

## Boot Integrity
A characteristic of the hardware, firmware, and software loaded during the booting process that it has not been tampered with. This can include hardware, BIOS, other firmware, and hypervisor software.

* **Boot Security/Unified Extensible Firmware Interface** (UEFI)
<br>UEFI addresses boot integrity by implementing Secure Boot. This ensures that only signed drivers and OS loaders can be invoked. The BIOS checks the loader, the loader checks the kernel objects for valid digital signatures. Another feature of UEFI is the Root of Trust, which ensures that the BIOS cannot undergo an unauthorized change, which utilizes a cryptographic key. 

* **Measured Boot**
<br>Also utilizes the Root of Trust, but instead of using signatures, uses a hash generated based on the process that have run. Stored in the Trusted Platform Module (TPM) platform configuration registers (PCRs).

* **Boot Attestation**
<br>Reporting of the state of a system in respect to components and their relationship to the Root of Trust. This information can be used remotely by a server to either allow or block a device from network services, such as a VPN.

## Database
Most database schemes have built-in encryption which enables encryption of sensitive data, while leaving non-sensitive data in plaintext. Generally, speed impact is negligible. 

* **Tokenization**
<br>Process of substituting a value (token) for a sensitive data element. Allows for processing of the data without exposing that data. 

* **Salting**
<br>Process of adding a random element to a value before performing a mathematical operation (like hashing). This means that two users with the same password would have different password hashes.

* **Hashing**
<br>A one-way function that takes a data element and outputs a fixed-length stream that represents that data. 

## Application Security
Two types of applications, commercial and in-house. Commercial applications generally have vulnerabilities.

* **Input Validation**
<br>Process of checking an input for expected values before use. Filters out attacks.

* **Secure Cookies**
<br>Cookies are text files sent with every request to a website. They help with functions like maintaining state, preferences, usage parameters, etc. They have an attribute called the _secure attribute_ which instructs the browser and server to only communicate over HTTPS.

* **HTTP Headers**
<br>There are many different headers that are used to control options and features of HTTP. Some security related response headers can be used to make the connection more secure. They could also be forged by attackers to manipulate the security settings of the session.

* **Code Signing**
<br>Application of a digital signature to code, which allows the end user to verify the integrity of the code. Also provides evidence of the source of the software.

* **Allow List**
<br>Lists of applications that are allowed to run on the OS.

* **Block List**
<br>A list noting which applications should not be allowed to run on a system. 

* **Secure Coding Practices**
<br>Involves proper handling of configurations, errors and exceptions, and inputs. Part of the software development life cycle methodology (SDLM).

* **Static Code Analysis**
<br>When code is examined without being executed. Can be performed by humans, but usually is automated. Searches through the code for weakness and vulnerabilities in syntax, use of libraries and function calls, and rules and semantics associated with logic and calls. 

* **Dynamic Code Analysis**
<br>When code is examined while the software is executed, either on a target system or an emulated system. Particularly important on embedded systems. 

* **Fuzzing**
<br>A brute force method of addressing input validation issues. Uses a large number of inputs to determine which causes problems. Can be used against network protocols, file protocols, and web protocols.

## Hardening
* **Open Ports and Services**
<br>Any service that is not going to be used on a system should be disabled, and the ports should be blocked by the firewall.

* **Registry**
<br>A repository of all information related to configurations of the OS and applications. Editing can be limited by group policy. Changes should also be monitored and logged. Additionally, periodic backups of the registry should be kept in a secure location.

* **Disk Encryption**
<br>Encryption of the data that is stored on a disk so that if it is stolen the attacker cannot read the information. Also makes use of the TPM PCR.

* **OS**
<br>Updates and patches should be applied whenever and wherever possible on phones, computers, and any other device with an OS. Least privilege should be used, and users should use strong passwords as well. 

* **Patch Management**
<br>The process used to maintain systems in an up-to-date fashion, including all required patches.
* Hotfix - Usually a small software update designed to address a specific problem. Also usually in reaction to a discovered major vulnerability.
* Patch - A larger software update that can address several of many software problems. Also can provide enhancements or additional capabilities.
* Service Pack - A large collection of patches or hotfixes rolled into a single package. Designed to bring a system up to the latest known-good level in one big update.

* **Third Party Updates**
<br>A vendor that provides services that check for updates and even may update the applications for you. Important to make sure that all of your applications are covered in the agreement, and that all applications are properly enrolled in their program.

* **Auto-Update**
<br>A function that many software vendors have implemented into their products that allows them to install updates automatically. 

## Self-Encrypting Drive/Full Disk Encryption (SED/FDE)
Methods of implementing cryptographic protection on hard drives and other storage media. Makes data on a machine inaccessible to anyone who has stolen the device, unless they are able to successfully authenticate.

* **Opal**
<br>A hardware based standard for implementing FDE and SED. Encryption keys are stored in the hard drive controller, and are never loaded into system memory. 

## Root of Trust, TPM, and Sandboxing
* **Hardware Root of Trust**
<br>The concept that if one has trust in a source's specific security functions, security can be promoted to higher layers of a system. Usually implemented in hardware that is isolated from the OS and the rest of the system. This would include TPM chips, signed Boot ROM. Also used to check the integrity of the BIOS and subsequent software and firmware loads.

* **Trusted Platform Module**
<br>A hardware solution on a motherboard that assists with key generation and storage, as well as random number generation. Keys stored here are separate from typical software channels, making it harder to access. Also supports other security functions through platform configuration registers (PCRs). These are cryptographically protected locations for critical information, such as data that forms the basis of the Root of Trust.

* **Sandboxing**
<br>The quarantine or isolation of a system from its surroundings. Used by programs with a high risk surface. Limits interactions with CPU and memory. Prevents issues with the sandboxed application from spilling onto the OS and other applications on the system.

# Ch.19 - Secure Network Design
## Load Balancing
A fault-tolerance method for mission-critical devices that moves a load across multiple servers so that one device is not overloaded.

* **Active/Active**
<br>When all load balancers are active. Allows for high performance, but if one fails, traffic will surge to the remaining load balancers. It would be a good idea to have a standby system as a backup.

* **Active/Passive**
<br>In this scheme, one load balancer is actively taking on traffic, while a passive load balancer is ready to step in if the primary system fails. This works to eliminate a single point of failure (SPOF).

### Scheduling
As it relates to load balancing, this is one of a few algorithms that a load balancer will use to decide which machine will receive the request. 

* **Affinity**
<br>Affinity-based scheduling is designed to keep a host connected to the same server across a session. This requires the load balancer to keep track of the session. One example where this is used is web applications.

* **Round-Robin**
<br>Round-robin scheduling is designed to send each new request to the next server in rotation. In this algorithm, all requests are sent to servers in equal amounts, regardless of server load.

* **Weighted Round-Robin**
<br>Round-robin scheduling that takes into account server load or other criteria when sending new requests.

### More Load Balancing Concepts
* **Virtual IP**
<br>Allows for multiple systems to be reflected back as a single IP, usually so a cluster of servers can easily be referenced.

* **Persistence**
<br>A condition of load balancing where a system connects to the same target server in a load-balanced environment. See affinity-based scheduling above.

## Network Segmentation
Configuration of networking devices to limit traffic access across different parts of a network. Generally, similar devices with similar connectivity needs are placed on a segment together.

* **Virtual Local Area Network** (VLAN)
<br>Behaves as a physical LAN, but is controlled using switches and software. Allows for significant network flexibility, scalability, and performance. Also makes administration easier.

* **Screened Subnet (Previously Known as Demilitarized Zone)**
<br>A zone between the untrusted Internet and the internal network. A screened subnet utilizes an outer and inner firewall at both egress points, which would enable detailed monitoring of the traffic coming through. Servers placed on a screened subnet (generally servers that offer internet-facing services such as web, email, or remote access) should be assumed as compromised. OS hardening should take place on these devices to reduce functionality, and therefore, the attack surface.

* **East-West Traffic**
<br>Traffic flowing within a network. In comparison, north-south traffic would be traffic flowing from the internal network to an external network.

* **Extranet**
<br>A semiprivate network that uses common network technologies (HTTP, FTP, etc.) to share information and provide resources to external business partners. Requires proper firewall management, remote access, encryption, authentication, and secure tunnels across public networks.

* **Intranet**
<br>A network similar to that of an extranet, but lies completely inside the trusted area of the network. This content is generally not available over the internet, unless data is duplicated to an internet-facing machine, or information is placed on an extranet.

* **Zero Trust**
<br>A security model that is centered on the belief that every request should not be trusted until authentication and authorization is verified.

## Virtual Private Network (VPN)
Technology that allows for two networks to connect securely across an unsecure stretch of network by tunneling across intermediate connections. Some protocols that enable this type of communication are L2TP, SSL/TLS, SSH, and the IPSec suite. This works because only the endpoints of the VPN are able to decrypt the packets that are sent. 

* **Always On**
<br>A VPN implementation that avoids the need for the end user to run a command, program, or other necessary setup step. The connection parameters are pre-established, and automation is used to configure any necessary settings once the client is connected to a network. 

* **Split Tunnel vs. Full Tunnel**
<br>A split tunnel solution only routes some information through the encrypted tunnel, removing some bottlenecks with slowness that may come with encryption. A full tunnel solution sends all data through the encrypted tunnel.

* **Remote Access vs. Site-to-Site**
<br>A site-to-site network connects two networks together over the Internet or another public network. Remote access is when an encrypted tunnel is used to form a connection between a user and a remote network. This has a similar effect to plugging directly into the network.

* **IPSec**
<br>A set of protocols developed to securely exchange layer 3 packets. Once a connection is established, it is possible to tunnel across lower layers. IPSec was designed to provide access control, connectionless integrity, traffic-flow confidentiality, rejection of replayed packets, data security (encryption), and data-origin authentication. See [IPSec](https://github.com/JoeyTaubert/SecurityPlus/wiki/Part-3---Implementation#ipsec) above for more. One thing to add is that tunnel and transport mode can be used at the same time, but slightly complicated and outside the scope of Sec+.

* **SSL/TLS**
<br>An application of encryption technology developed for transport-layer protocols across the Web (protects web traffic). Uses PKI methods to exchange a symmetric key. TLS is the accepted standard today, although the term SSL is still used. Does not have a port because, generally, protocols have implemented a "secure" version that runs on a specific port (i.e. HTTPS runs on 443/tcp).

* **HTML5**
<br>The current version of the hypertext markup language standard. Developed to handle the modern web content of audio and video, and to enhance the ability of the browser to function without add-ins like Flash, Java, and browser helper objects. HTML5 adds the ability to connect to a VPN by implementing a secure HTML5-based remote access solution.

* **Layer 2 Tunneling Protocol** (1701/udp)
<br>L2TP is a implementation on hardware like routers that enables the creation of a VPN. Found in Microsoft's Routing and Remote Access Service (RRAS). Some of its expansions include the ability to concentrate VPN traffic over high-bandwidth lines, use of IPSec and encryption protocols, and it can use AAA services like RADIUS AND TACACS+.
* History: Came from the Layer 2 Forwarding (L2F) protocol, which was built by Cisco to address issues with Point-to-Point Tunneling Protocol (PPTP), which was designed around Point-to-Point Protocol (PPP).  

## DNS
A protocol for the translation of names into IP addresses. Utilizes a hierarchy of servers across the internet to retrieve results. For generic lookups, 53/udp is used. For zone transfers, 53/tcp is used. 

* **Split-Horizon DNS**
<br>Involves setting up separate DNS servers for two or more environments (internal/external use). Can potentially provide different DNS responses to the same query.

* **DNSSEC** (53/tcp)
<br>Extensions to DNS that enables origin authentication, authenticated denial of existence and data integrity, all through cryptography. Does not provide availability or confidentiality. This is because DNSSEC responses are authenticated, but not encrypted. Generally uses TCP because the window size of 4096 bytes are needed over the UDP maximum of 512. 

## Network Access Control (NAC)
Management and review of endpoints as they connect to the network on a case-by-case basis. Based on the idea that each connection added to a network increases risk. There are two technologies at the moment, although neither is widely implemented:
* Microsoft's Network Access Protection (NAP): Uses dedicated servers to measure the system health of the connecting machine. Is the machine patched and updated, does it have AV, does it comply?
* Cisco's Network Admission Control (NAC): Uses a dedicated server to enforce policies chosen by the network administrator, as well as other details like if software is up-to-date, and the security posture of the connection machine.

* **Agent and Agentless**
<br>As it relates to NAC, an agent is code that is stored on the host machine for activation and use when the machine attempts to connect to the network. An agentless solution stores this code on the network, which will be loaded into a system's memory for perform its checks. Agentless NAC can be implemented through AD, or an IPS. 

## In/Out of Band Management
* **In-Band Management**
<br>Network management of a system where the management channel is the same channel as the data channel. Simplistic, but relies that the data channel is flowing properly.

* **Out of Band Management**
<br>Network management of a system where the management channel is a separate channel from the data channel. Allows for active management of a device.

## Port Security
A capability provided by switches that enables control of which devices and how many of them are allowed to connect via each port on a switch through the use of MAC addresses (also, see MAC Filtering below).
* Static Learning: A specific MAC address is assigned to a port.
* Dynamic Learning: Allows the switch to learn MAC addresses when they connect.
* Sticky Learning: Allows the switch to learn MAC addresses when they connect, but also stores the information in persistent memory. The effect is that an attacker should not be able to change settings just by power cycling the switch.

* **Broadcast Storm Prevention** (Flooding)
<br>Flood guards are used to mitigate flood attacks. They monitor the traffic rate and percentage of bandwidth occupied by broadcast, multicast, and unicast traffic. Based on this analysis, an attack can be detected and traffic can be blocked. Applies to ICMP/ping floods/smurf attacks, SYN floods, and other traffic flooding.

* **Bridge Protocol Data Unit Guard** (BPDU Guard)
<br>Spanning Tree Protocol (STP) uses Bridge Protocol Data Units (BPDUs) packets to function. Attackers can send multiple BPDUs to a switch to force recalculations, which can lead to DoS. A BPDU guard can be used to detect and drop these packets.  

* **Root Guard**
<br>A Root Guard can be set up on per-port basis to protect ports that will never be set up to be the root bridge for a VLAN. This prevents an attackers from changing the topology by asserting a lower bridge ID.

* **Loop Prevention**
<br>Layer 2 has no countdown like TTL to drop looping packets. However, Spanning Tree Protocol (STP) is a good loop prevention mechanism that acts to trim connections that are not part of the spanning tree connecting all of the nodes.

* **Dynamic Host Configuration Protocol Snooping** (DHCP Snooping)
<br>A defense against DHCP spoofing (rogue DHCP server). Utilizes a rouge DHCP device that examines DHCP responses at the switch level, and does not forward the response if it is from an unauthorized DHCP server. 

* **MAC Filtering**
<br>Selective admission of packets based on a list of approved MAC addresses. Used on switches as a method of authentication.

## Network Appliances
Machines that provides services across a network.

* **Jump Servers**
<br>A hardened system on a network specifically used to access devices in a separate security zone (ex. screened subnet).

### Proxy Servers
A device that takes requests from a client system and forwards them to the destination server on behalf of the client. Can be used to filter out undesirable traffic traffic and prevent employees from accessing certain websites (control and filter outbound requests).

* **Forward**
<br>A forward proxy will forward requests to servers based on defined parameters (externally facing). Examples would be to bypass firewall restrictions, act as a (malicious) cache server, and change your IP address (before NAT was adopted).

* **Reverse**
<br>A reverse proxy is usually installed on the server side of a network connection (internally facing), like in front of a group of web servers. It will intercept incoming requests, and perform functions on that traffic such as traffic filtering, SSL/TLS decryption, serving of common static content, and load balancing.

### Network Based Intrusion Detection System/Network Based Intrusion Prevention System (NIDS/NIPS)
NIDSs are designed to detect, log, and respond to unauthorized network or host use, both in real time and after the fact. NIPSs have extra functionality that can take direct action to block an attack with predefined actions. Some components of an NIDS include:
* Traffic Collector: Collects activity/events for the IDS to examine. Can copy traffic off the network as well (sniffer).
* Analysis Engine: Examines collected traffic by comparing it to known patterns of suspicious or malicious activity store in the signature database.
* Signature Database: A collection of patterns and definitions of known suspicious activity.
* User Interface and Reporting: The mechanism where a user can interact and operate the IDS.

* **Signature Based**
<br>This NIDS model relies on signatures of malicious activity for detection. Low false-positive rate, but must keep signatures up to date.

* **Behavior**
<br>A behavioral model relies on a collected set of data considered "normal behavior." High false-positive rate, but can detect zero-day attacks. 

* **Heuristic**
<br>The heuristic model uses AI to detect malicious traffic. This can enable detection of traffic that varies slightly from any signatures or "normal behavior" traffic.

* **Anomaly**
<br>Also relies on a "normal behavior" data set to identify suspicious traffic. Can use AI to build some of these triggers.

* **Inline/In-Band vs. Passive/Out-of-Band**
<br>In-band NIDS uses an inline sensor that makes and enacts decisions quickly. An out-of-band NIDS uses a passive sensor, which allows for detection in a wider array of traffic types, but does have some delay in reporting.

## More Network Security Concepts
* **Hardware Security Module** (HSM)
<br>A dedicated USB or network device used to manage or store encryption keys. Can also assist in cryptographic operations like encryption, hashing, or applying digital signatures. 

* **Sensors**
<br>As it relates to network security, devices that capture data and act upon it. There is a wide array of sensors with functionalities like reporting on observations, creation of an event based on readings, and some can even take action based on predefined rules.

* **Collectors**
<br>A sensor or concentrator (combination of sensors) that collects data for processing by other systems.

* **Aggregators**
<br>A device that takes multiple inputs and combines them into a single output.

## Firewalls
A hardware product, software product, or combination of both with the purpose of enforcing a set of network security policies across network connections. Security policies are the rules that define what traffic is permissible and what traffic is to be denied.

* **Web Application Firewall** (WAF)
<br>A device that performs restrictions based on rules associated with HTTP/HTTPS traffic on a granular level. Technically considered a content filter. Can be used to protect websites from common attacks like XSS, fuzzing, and buffer overflow. Also, with proper credentials, can do TLS inspection.

* **Next-Generation Firewalls** (NGFWs)
<br>Firewalls that employ stateful packet filtering, that is, analysis beyond just IP address and port number. 

* **Stateful Packet Inspection**
<br>A property of NGFWs. They can keep track of the state associated with a communication, and can make decisions based on behaviors that do not align with that state (i.e. block a response packet that was received before one was expected).

* **Stateless Packet Inspection**
<br>A property of typical network firewalls that filters traffic based on IP addresses and ports.

* **Unified Threat Management** (UTM)
<br>A marketing term for all-in-one devices designed for network security. Combines switching, firewall, IDS/IPS, anti-malware, anti-spam, content filtering, and traffic shaping. Generally placed at the edge of the network. In this fashion, however, it could be a single point of failure (SPOF).

* **Network Address Translation Gateway** (NAT Gateway)
<br>A device that is implemented as the default gateway for endpoints to perform NAT functions. Three types of NAT:
* Static NAT: Maps a private IP to a public IP.
* Dynamic NAT: Maps a private IP to a public IP grabbed from a configured pool of registered public IPs.
* Port Address Translation (PAT): Maps many private IPs to the same public IP. The device handling PAT will replace the source (private) IP with the NAT (public) IP, and replace the source port field with a port that is from an available connection pool. This is recorded so the process can be reversed upon receiving a response.

* **Content/URL Filter**
<br>Used to limit specific types of content across the Web to users. Utilizes a set of predefined rules to make decisions. A problem with these is that sometimes the blocking can be too broad. 

## Even More Secure Network Design Concepts
* **Access Control List** (ACL)
<br>Can be applies to file systems, network access, and operating systems. In the context of network security, ACLs can control who gets to change network configurations, who can pass through specific network devices/firewalls, and many other decisions.

* **Route Security**
<br>While the route a packet takes is not directly under your control, protocols like BGP, IS-IS, OSPF, EIGRP, and RIPv2 do have functionalities that can provide extra route security.

* **Quality of Service** (QoS)
<br>Use of specific technologies on a network to guarantee the network's ability to manage traffic based on a variety of indicators. This device can ensure that traffic that is time sensitive (i.e. video) takes precedence over other traffic that is not as sensitive (i.e. loading a website).

* **Implications of IPv6**
<br>Some good and some bad
* End-to-End Encryption: Good for confidentiality, bad for network monitoring.
* Secure Neighbor Discovery (SEND) Protocol: Alleviates ARP poisoning attacks.
* No need for NAT/new protocols: The large address space eliminates the need for NAT. Additionally new protocols like ICMPv6, DHCPv6, and others means that networks will need to undergo some redesigning. In a majority of cases, these protocols are completely new.

* **Port Spanning/Port Mirroring**
<br>Most enterprise switches have the ability to copy the activity of ports through a Switch Port Analyzer (SPAN), aka port mirror. This technology has issues with large amounts of data.

* **Port Taps**
<br>Uses a separate device called a test access port (TAP), which is a passive signal-copying mechanism installed between two points on the network. Is not effected by large amounts of traffic. These devices can also be used by attackers to conduct MITM attacks.

* **Monitoring Services/Network Security Monitoring** (NSM)
<br>Network security monitoring is the process of collecting and analyzing network data to detect unauthorized activity. Serves to detect a failure, rather than provide preventative protections.

* **File Integrity Monitoring**
<br>A series of internal processes that can validate the integrity of OS and application files. Generally involves checking hashes of installed programs/packages/files against the known correct value. Can be automated with tools. In Windows, you can check system files with <code>sfc /scannow</code>. In Linux, you can run <code>debsums</code>.

# Ch.20 - Wireless Security
## Cryptographic Protocols
Standards used to describe cryptographic methods and implementations used to ensure interoperability between different vendor's equipment. WEP was first used, which uses a cipher (RC4 stream) to encrypt data flowing across the network. WPA took this further by adding Temporal Key Integrity Protocol (TKIP), which utilizes a secret password, the MAC address, and an IV to create a different encryption key for each packet.

* **Wi-Fi Protected Access 2** (WPA2)
<br>Also known as 802.11i, it uses 802.1x to provide authentication, and uses Advanced Encryption Standard (AES) for encryption (block cipher). Specifies the use of the Counter Mode with CBC-MAC Protocol (Cipher Block Chaining-Message Authentication Codes Protocol, or CCMP). 
* WPA2-Personal (PSK): Generates the encryption key based on the pre-shared key and the SSID
* WPA2-Enterprise: Generates the encryption key based on 802.1x, which leads to a stronger key

* **Wi-Fi Protected Access 3** (WPA3)
<br>Instead of a PSK, it uses Simultaneous Authentication of Equals (SAE), which makes simple passwords harder to break. Integrates with backend authentication infrastructure like RADIUS servers. Also can use elliptic curve DH key exchanges and Digital Signature Algorithm (DSA) to provide fast and strong authentication (forward secrecy). Other cryptographic improvements include:
* Authenticated Encryption: GCMP-256 (256-bit Galois/Counter Mode Protocol)
* Key Derivation and Confirmation: HMAC-SHA-384 (384-bit Hashed Message Authentication Code with Secure Hash Algorithm)
* Key Establishment and Authentication: ECDH and ECDSA (Elliptic Curve Diffie-Hellman exchange and Elliptic Curve Digital Signature Algorithm using a 384-bit elliptic curve)
* Robust Management Frame Protection:   BIP-GMAC-256 (256-bit Broadcast/Multicast Integrity Protocol Galois Message Authentication Code)

* **Counter Mode/CBC-MAC Protocol** (CCMP/Counter Mode with Cipher Block Chaining-Message Authentication Code Protocol)
<br>CCMP is a data encapsulation encryption mechanism designed for wireless. The mode in which the AES cipher is used to provide message integrity. Requires specific hardware.

* **Simultaneous Authentication of Equals** (SAE)
<br>A password-based key exchange method developed for mesh networks. Secure against passive monitoring, as it uses the Dragonfly protocol for the exchange. Creates a cryptographically strong shared secret using a zero-knowledge key generation method. 

## Authentication Protocols
* **Extensible Authentication Protocol** (EAP)
<br>A wireless authentication protocol that expands on Point-to-Point Protocol (PPP). Can support multiple authentication mechanisms such as tokens, smart cards, certificates, one-time passwords, and public key encryption authentication. 

* **Protected Extensible Authentication Protocol** (PEAP)
<br>Encapsulates EAP in a TLS tunnel for protection.

* **Extensible Authentication Protocol Flexible Authentication via Secure Tunneling** (EAP-FAST)
<br>Cisco standard that builds on LEAP that passes a Protected Access Credential (PAC) that is used to establish a TLS tunnel. 

* **EAP-TLS**
<br>Open standard that uses TLS to secure the authentication process. This commonly requires implementation of client-side certificates, which means an attacker must also possess the key for the client-side certificate to break the TLS channel.

* **EAP-Tunneled TLS** (EAP-TTLS)
<br>The server still authenticates to the client with a certificate, but it tunnels the client side of the authentication. This allows for legacy authentication protocols like Password Authentication Protocol (PAP), Challenge-Handshake Authentication Protocol (CHAP), MS-CHAP, and MS-CHAP-V2. Protects from MitM, and does not require client-side certificates.

* **IEEE 802.1x**
<br>An authentication standard for port-based authentication services between a user and an authorization device, like an edge router. Commonly used on WAPs before admitting a device to the wireless network. For wireless authentication, either uses 802.11i (WPA2) or EAP-TLS or PEAP-TLS.

* **Remote Authentication Dial-in User Service Federation** (RADIUS Federation)
<br>RADIUS federation allows users to use their normal credentials across trusted networks. For example, a user can use their organization credentials to access resources on another (trusted) organization's network.

## Methods
* **WPA2 PSK vs. Enterprise vs. Open**
* In PSK mode, the key should be at least 20 random characters to mitigate brute forcing. 
* Enterprise mode usually employs 802.1x and a RADIUS authentication server which allows for a username and password method alongside NAC integration. 
* Open System authentication is a WEP concept that involves sharing of a secret key based on the SSID. If the client is able to match the SSID with the AP, it is given an authentication code that can be used for that session.

* **Wi-Fi Protected Setup** (WPS)
<br>Was developed for easy connection of devices to Wi-Fi networks through the push of a button and a 8 digit PIN. Uses a series of EAP messages that have been shown to be susceptible to brute force attacks. This would reveal the PIN and subsequently the WPA/WPA2 password. For this reason it should be disabled.

* **Captive Portals**
<br>Use of an HTTP client to handle authentication on a wireless network. Commonly seen on public hotspots. 

## Installation Considerations
* **Site Surveys**
<br>Involves several steps of mapping the floor plan, testing for RF interference, testing for RF coverage, and analyzing material via software. Additionally, after deploying APs, the site should be surveyed again using a heat map to see the real signal strength vs. the predicted. This technique can also be used for auditing and finding rogue devices.

* **Heat Maps**
<br>A map of wireless signal coverage and strength as it relates to the floor plan. Created by a Wi-Fi analyzer. 

* **Wi-Fi Analyzer**
<br>An RF device used to measure signal strength and quality. Can also be used to determine channel interference.

* **Channel Overlays**
<br>The concept that 2.4 GHz networks all fall between 2400 MHz and 2500 MHz. In this 100 MHz range, there are 11 channels that have some overlap. Routers have an auto function to avoid high congestion channels, however, most organizations use channels 1, 6 and 11. 

* **Wireless Access Point Placement** (WAP Placement)
<br>WAPs should be placed so that signal bleed is reduced. Additionally, they should be placed so the entire building is covered internally. Other considerations of throughput, power availability, and network availability should be planned for as well.

* **Controller and Access Point Security**
<br>Physical and logical security. WAPs should be placed in physically secure locations. Additionally, secure methods like WPA2/WPA3 and EAP-TTLS should be used.

# Ch.21 - Secure Mobile Solutions
## Connection Methods and Receivers
* **Cellular**
<br>Use of mobile telephony circuits (3G, 4G, LTE, 5G) for wireless connection. Robust infrastructure has been deployed across the world, but may lack in remote areas.

* **Wi-Fi**
<br>Radio communications on the 2.4 GHz or 5 GHz frequency. 

* **Bluetooth**
<br>Short to medium range, low-power wireless protocol that operates at 2.4 GHz. 

* **Near Field Communication** (NFC)
<br>Set of wireless technologies that enables smartphones and other devices to establish radio communication within 10 cm. Seen in mobile payment systems (tap to pay).

* **Infrared** (IR)
<br>A band of electromagnetic energy that is invisible to the human eye. Does not penetrate through solid walls. This has actually been used for exchanging data between wireless peripherals and mobile devices. Also can be used to connect nodes in a network configuration, but it is slow.

* **Universal Serial Bus** (USB)
<br>The standard for connecting devices with cables. Also used for flash memory-based storage devices.

* **Point-to-Point**
<br>Communication with one endpoint at each end, a single transmitter talking to a single receiver. An example of this would be Bluetooth.

* **Point-to-Multipoint**
<br>Multiple receivers for a transmitted signal. 

* **Global Positioning System** (GPS)
<br>A series of satellites that provides nearly global coverage of highly precise time signals that, via triangulation, can provide a precise location in all three dimensions. Operates on the 6 GHz band. Enables geolocation and geofencing.

* **Radio Frequency Identification** (RFID) 
<br>Tags used to hold and transmit information in a wide arrange of use cases. They generally don't need to be physically out to work, just within a range (from centimeters to 200 meters, depending on the tag type). Some security standards that apply are ISO/IEC 18000 and ISO/IEC 29167 for cryptography, and ISO/IEC 20248 for digital signatures. Susceptible to eavesdropping/sniffing, cloning, and replay attacks. 

## Mobile Device Management (MDM)
A marketing term for a collective set of commonly employed protection elements associated with mobile devices. Enforces policies like:
* Strong passwords
* Encryption of data on device
* Device locking after a certain period of time
* Enrollment
* Provisioning
* Updating
* Tracking
* App management
* Capability to remotely lock a device
* Capability to wipe the device remotely or after a certain number of failed logins

* **Application Management**
<br>Method of managing the installation, updating of software. Apple and Android have built-in operations as part of their operating systems to integrate with MDMs.

* **Content Management**
<br>The set of actions used to control content issues, such as what content is available, and to what apps the content is available to. 

* **Remote Wipe**
<br>The ability to wipe and restore a device to factory settings remotely. Can lead to data loss of pictures and files, but safer than allowing an attacker infinite time to break encryption.

* **Geofencing**
<br>Use of GPS and/or RFID technology to create a virtual fence around a particular location and detect when mobile devices cross the fence. Can be turned off on the device by turning off location services.

* **Geolocation**
<br>Tracking the movement and location of mobile devices.

* **Screen Locks**
<br>This refers to password locking a device, either with a PIN, biometrically, or an actual password.

* **Push Notification Services**
<br>Services that deliver information to mobile devices without a specific request from the device. Usually used by apps to indicate that content has been updated.

* **Passwords and PINs**
<br>Common security mechanisms used to secure mobile devices from unauthorized use.

* **Biometrics**
<br>Used across mobile devices in different ways. They should be considered a convenience factor as things like facial recognition have been proven to be bypassable.

* **Context-Aware Authentication**
<br>Use of contextual information as ground to permit or deny access to a resource. Could include who the user is, what machine they are connected to, how the connection was made, etc.

* **Containerization**
<br>Method of dividing a device into a series of containers. These can divide the personal data from the work data. They can also separate applications, or really anything else on the device.

* **Storage Separation**
<br>A logical separation of storage, sometimes referred to as virtual containers. Should be used to contain and handle corporate or sensitive data.

* **Full Device Encryption** (FDE)
<br>Mobile device equivalent of full disk encryption (also FDE). 

## Managing Mobile Device Risk
* **MicroSD Hardware Security Module** (MicroSD HSM)
<br>A MicroSD HSM is an HSM in a MicroSD form factor. Provides for portable storage of cryptographic keys. The MicroSD is loaded with an application that manages the typical HSM functions, like backup, restore, and other PKI functions.

* **MDM/Unified Endpoint Management** (UEM)
<br>Unified enterprise solution that includes all endpoints such as PCs, laptops, phones, tablets, wearables, etc.

* **Mobile Application Management** (MAM)
<br>Controls the deployment, updating, and configuration of vendor provided or in-house applications on devices. 

* **Security Enhanced Android** (SEAndroid)
<br>A mobile version of SELinux that enforced mandatory access control (MAC) over all processed, even processes running with root privileges. Its core principle is default denial.

## Enforcement and Monitoring Items
* **Third-Party Application Stores**
<br>This would be the App Store and the Play Store. Applications add risk to an enterprise device and should be managed so non-standard applications cannot be downloaded.

* **Rooting/Jailbreaking**
<br>A process where the user escalates their privilege level and bypasses the OSs limitations. Because the OS controls have been circumvented, it opens the device up to even more vulnerabilities. Rooting commonly refers to Android, while Jailbreaking refers to Apple.

* **Sideloading**
<br>Process of adding applications to a mobile device without the use of the authorized app store. The risk is that the app has not gone through proper screening.

* **Custom Firmware**
<br>Firmware for a device that has been altered from the original factory settings. Added functionality, but if done improperly, can introduce security holes.

* **Carrier Unlocking**
<br>The process of breaking the lock to a single carrier on a device. Usually achieved by inputting a special key sequence to unlock the device.

* **Firmware OTA Updates** (over-the-air)
<br>Process for updating the firmware on a device.

* **Camera Use**
<br>Photos contain metadata with GPS information, among other things. Corporations should be aware of the legal implications as well.

* **Short Message Service/Multimedia Message Service/Rich Communication Services** (SMS/MMS/RCS)
<br>Text communications should be addressed in a security policy. RCS is the new features of text that handle video, audio, stickers, groups, etc.

* **External Media**
<br>An item or device that can store data. These devices can have their data exfiltrated, or be sources of delivering malware to the enterprise. A policy needs to identify where these devices exist and where they should be banned. Furthermore, this needs to be enforced.

* **USB On-The-Go** (USB OTG)
<br>A standard for mobile devices that facilitates connections between a mobile device and other devices. Allows for switching of which way power flows, as well as adding peripherals and other devices.

* **Recording Microphone**
<br>Policies should be developed for where these should be used/allowed and where they should not be used.

* **GPS Tagging** (Geotagging)
<br>The functionality that when a photo is taken by a camera, GPS data is saved in the metadata. Should be turned off unless it is actually needed.

* **Wi-Fi Direct/Ad Hoc**
<br>In Wi-Fi Direct, two Wi-Fi devices connect to each other in a single hop (i.e. a device connects to a WAP). In Ad Hoc, multiple devices connect to each other in a way that they can all communicate to each other.

* **Tethering**
<br>Connecting a device to a mobile device for the purpose of sharing the network access.

* **Hotspot**
<br>Refers to the specific network equipment, an endpoint for a wireless solution, or the physical area that connectivity has been provided. 

* **Payment Methods**
<br>Mobile devices now have payment capabilities through NFC and should be considered in a security policy.

## Deployment Models
There are a few different mobile device deployment models based on how security and policies will be enforced, and what devices are supported.

* **Bring Your Own Device** (BYOD)
<br>When employees use their personal devices for workplace purposes. It is less cost for the organization, but limits the corporate control that can be put on a device.

* **Corporate-Owned, Personally Enabled** (COPE)
<br>Employees are given a mobile device by the corporation, but are permitted to use it for personal uses. Allows for security control over the device while addressing user concerns of personal functionality.

* **Choose Your Own Device** (CYOD)
<br>The device is still owned by the organization, but the user gets to choose the preferred device.

* **Corporate Owned, Business Only** (COBO)
<br>The company supplies the device and it is restricted to company-only use. This requires employees to carry two devices, but provides the best control over the device.

* **Virtual Desktop Infrastructure** (VDI)
<br>VDI eliminates the need to give out or ship laptops to employees. The enterprise can set up a virtual desktop environment that is security compliant and spins up instances of machines as needed. These can be accessed through a virtual connection or remote desktop connection. 

# Ch.22 - Implementing Cloud Security
## Cloud Security Controls
Cloud security controls are shared between the user and the cloud provider. There are various levels of shared responsibilities in different cloud models. These responsibilities are defined in a service agreement with the cloud provider.

* **High Availability Across Zones** (HA Across Zones)
<br>Use of redundant hardware and software in separate availability zones (AZ) in a cloud model to provide nearly full-time availability. Additionally, the failover process should be built across zones so an application can switch zones if needed.

* **Resource Policies**
<br>Controlled by policies that essentially act as an authorization model for the cloud. Resource policies define the groups, resources allowed, and integration with the IAM solution.

* **Secrets Management**
<br>Policies and procedures for securing data in the cloud through protection like encryption and integration with IAM. Also involves controlling encryption keys.

* **Integration and Auditing**
<br>Relates to assessing the implementation of security controls on the cloud platform. Audits attempt to address these issues along with the specific issues that come up in cloud environments. Can also involve data security requirements like SOC 2, HITRUST, PCI, and FedRAMP. 

### Storage
Security considerations for cloud storage are based on the same considerations for on-site storage. Permissions, encryption, and replication are all major factors.

* **Permissions**
<br>Usually controlled via IAM systems. This handles the permissions for data access, modification, etc.

* **Encryption**
<br>Data stored in the cloud should be encrypted, and the keys should be under the control of the enterprise. 

* **Replication**
<br>Data replication in the cloud can be shared across many systems for purposes of availability, backups, performance, etc. This eliminates a single point of failure.

* **High Availability**
<br>High availability storage is made possible through the use of multiple physical systems working together to ensure data is redundantly and resiliently stored.

### Network
Most cloud services are offered through a network controlled by the cloud service provider (CSP). 

* **Virtual Networks**
<br>Most networking in the cloud involves a virtual network overlayed on top of a physical network. This gives user's control to manipulate the network, without changing the underlying network. Can include software-defined networking (SDN) and network function virtualization (NFV) to make it easier to perform the desired networking tasks in the cloud.

* **Public and Private Subnets**
<br>The cloud is commonly seen using public facing subnets for its functions. However, private subnets can still be used in cloud, they just require a cloud-based IAM system to determine who is authorized to access what system.

* **Segmentation**
<br>Network process of separating network elements into segments and regulating traffic between these segments. On the extreme side, there is microsegmentation, which is an element of zero-trust.

* **API Inspection and Integration**
<br>API content inspection is an active measure to prevent errors from propagating through a system and causing issues with other systems.

### Compute
Security requirements need to be addresses as data comes and goes from the compute element of a cloud system.

* **Security Groups**
<br>Sets of rules and policies associated with a cloud instance. Includes network/firewall rules, IAM/permissions rules, etc. The main principle at play is that it is easier to place users in groups to do checks, rather than do checks on the permissions of each user.

* **Dynamic Resource Allocation**
<br>The capability of a cloud environment to scale resources up or down on the fly based on the current load. Saves costs during times of decreased load.

* ***Instance Awareness*
<br>A property of firewalls, secure web gateways, and cloud security access brokers (CASBs). Instance awareness determines if the next system in a communication chain is legitimate or not. 

* **Virtual Private Cloud Endpoint** (VPC Endpoint)
<br>Allows connections to a from a virtual private cloud instance to other resources without going out over the Internet. They are virtual elements, so they can scale, are redundant, and highly available. Like a secure tunnel for the VPC.

* **Container Security**
<br>The process for implementing security tools and policies to ensure a container is running as expected. Containers have all of the necessary OS elements to run an application. The packaging of the application into one operational unit is called a manifest.

## Solutions
* **Cloud Security Access Broker** (CASB)
<br>A security policy enforcement point placed between cloud service consumers and providers to manage security policies while cloud-based resources are accessed. Can be on-premise or cloud-based. 

* **Application Security**
<br>The security itself does not change, but who does the security can vary. If the enterprise has agreed to do the security, it is very similar to an on-premise application. If the cloud provider is securing the application, auditing should be done to ensure the security was applied correctly. The cloud service agreement is important to understand.

* **Next-Generation Secure Web Gateway** (SWG)
<br>A network security service located between the users and the Internet. SWGs inspect web requests against policy to ensure malicious apps and websites are blocked and inaccessible. Includes URL filtering, application control, data loss prevention, antivirus, and HTTPS inspection. It is next-generation due to its ability to analyze at the application layer.

### Firewall Considerations in a Cloud Environment
Because the network perimeter has almost completely disappears, there are some extra firewall considerations that need to be taken.

* **Cost**
<br>Cost considerations for a cloud environments should include security functions as well. If the firewall is not built into the environment, considerations should be made to provide your own. 

* **Need for Segmentation**
<br>Segmentation allows for more security checks between critical elements of a system. Critical data should be segmented from the network and only a small group of users should be allowed to access it. Firewalls are used to create these segments should be managed closely as part of the cloud service agreement.

* **Open Systems Interconnection Layers** (OSI Layers)
<br>Today's attacks are conducted at higher layers of the OSI model that only next-generation firewalls (NGFWs) and secure web gateways (SWGs) can detect. In combination with security orchestration, automation, and response (SOAR) frameworks, these tools can be very effective.

# Ch.23 - Identity and Account Management Controls
## Identity
The process of ascribing a computer ID to as specific user, computer, network device, or computer process. Typically performed once, when a user ID is issues to a particular user.

* **Identity Provider** (IdP)
<br>A system or service that creates, maintains, and authenticates identity information. Can be for a single system, or across an enterprise. Can be operated locally, distributed, or federated. Some common standards associated with IdP is Security Assertion Markup Language (SAML), OpenID, and OAuth. 

* **Attributes**
<br>The characteristics of an identity. This includes name, department, location, login ID, ID number, email address, etc. Usually stored in LDAP/AD.

* **Certificates**
<br>Certificate-based authentication is a way to prove identity by providing a certificate. Generally, digital certificates are files that are sent as an attachment to a message to verify the message really came from who it says it came from. If a certificate is stored in way that ensures it cannot be tampered with, it is a viable way to identify.

* **Tokens**
<br>An access token is a physical object that identifies specific access rights. It is something you have. These devices generally display a code or password that rotates every 60 seconds. This code would be provided alongside something like a username or employee number.

* **SSH Keys**
<br>Credentials used by the SSH protocol. They are exchanged using public key cryptography.

* **Smart Cards**
<br>Devices in a credit card form factor that stores cryptographic tokens associated with an identity. A Personal Identity Verification (PIV) card is used by the U.S. government for federal employees and contractors. The Common Access Card (CAC) is used by the DoD.

## Account Types
Management of privileges generally takes place at either the user or group level. 

* **User Account**
<br>Refers to the account credentials used when accessing a computer system. Users are commonly given a user ID, which is a unique alphanumeric identifier.

* **Shared and Generic Accounts/Credentials**
<br>Shared accounts remove any good mechanisms of accountability for the actions of the account. They should only be used when necessary, like to enable specific functionality. For example, a PC running in kiosk mode might use a generic account to boot up. 

* **Guest Accounts**
<br>Granted limited permissions and access, and used primarily for visitors. For this reason, monitoring and logging are not particularly helpful. Guest accounts should be disabled when not needed.

* **Service Accounts**
<br>Accounts that are used to run processes that do not require human intervention to start, stop, or administer. Should only be granted enough permission to run the job the support.

## Account Policies
Policies that ensure necessary steps are taken to enact a secure password solution, by both users and the password infrastructure system.

* **Password Complexity**
<br>Password complexity requires user's passwords to contain characters from three of the four following groups: uppercase letters, lowercase letters, numbers, and symbols.

* **Password History**
<br>This includes prohibiting use of (6 for example) previously used passwords, and enforcing a minimum/maximum password age. The minimum password age would prevent users from cycling back to a previous password.

* **Password Reuse**
<br>Passwords should never be reused. However, official guidance says that passwords should not be reused for a year, or at least 6 changes.

* **Time of Day**
<br>Time of day restricts an account to only allow access at certain times. This can be set through AD Group Policy.

* **Network Location**
<br>This type of restriction only allows an account to authenticate from specific subnets.

* **Geofencing**
<br>Use of GPS or RFID technology to create a virtual fence around a particular location and detect when mobile devices cross the fence. Enables devices to be recognized based on location and have actions taken.

* **Geotagging**
<br>The process of applying geotags (location information) to an item. Usually encoded as longitude and latitude.

* **Geolocation**
<br>As it relates to mobile devices, the recording and tracking of location information.

* **Time-Based Logins**
<br>Authentication based on a specific time of day or within a specific time interval combined with a specific location. 

* **Access Policies**
<br>A set of policies to assist in the management of the access control system. This includes: password policies, account expiration, and account recovery.

* **Account Permissions**
<br>The problem of who should have permissions over which objects. This requires a well developed policy around access control schemes. General types of accounts are administrator, standard user, and guest. 

* **Account Audits**
<br>An independent verification that the policies associated with the accounts are being followed. This can, but does not have to, include an independent auditor, or a password cracking utility.

* **Impossible Travel Time/Risky Login**
<br>This includes situations where a user that is already logged in at one location becomes logged in a second time at another, separate location. This also occurs when a user logs out from one location, and then is logged in at another location that is much too far to be the same human.

* **Lockout**
<br>Typically refers to temporarily blocking the account from logging in. A common example of this is when a user types their password in wrong too many times, then becomes locked out for 30 minutes. This can slow down a brute force attack.

* **Disablement**
<br>When an account is put into a disabled state is can no longer be accessed. This is preferred over deletion because deleting an account could result in permission and ownership problems.

# Ch.24 - Implement Authentication and Authorization
## Authentication Management
* **Password Keys**
<br>The master key to the password vault, which would be used to encrypt and decrypt the rest of the passwords.

* **Password Vaults**
<br>Software mechanisms designed to manage the problem of users having a different password for each system. Additionally, these can be built into the OS, like keychain for macOS. OS-based vaults are considered more secure than browser vaults.

* **Trusted Platform Module** (TPM)
<br>A hardware solution on the motherboard that assists with cryptographic key generation and storage, and random number generation. It is not assessable via normal channels through software, and is physically separate from the hard drive.

* **Hardware Security Module** (HSM)
<br>A device used to manage or store encryption keys. Also assists with encryption, hashing, or applying digital signatures. 

* **Knowledge-Based Authentication**
<br>When identify of a user is verified through a piece of common knowledge. 

## Authentication Protocols
* **Extensible Authentication Protocol** (EAP)
<br>See [Authentication Protocols](https://github.com/JoeyTaubert/SecurityPlus/wiki/Part-3---Implementation#authentication-protocols) for EAP, PEAP, EAP-FAST, EAP-TLS, and EAP-TTLS.

* **Challenge-Handshake Authentication Protocol** (CHAP)
<br>Provides authentication across a point-to-point link using PPP. It works by sending the client a challenge, the client does some hashing calculation and sends the response, and if the response is what the server expected, the session continues. Relies on a shared secret for this calculation. 

* **Password Authentication Protocol** (PAP)
<br>Depreciated standards that involves a two-way handshake that sends the username and password over cleartext.

* **802.1x**
<br>An authentication standard that supports port-based authentication services between a user and an authorization device. Seen commonly on WAPs.

* **Remote Authentication Dial-In User Service** (RADIUS) (1812/udp (authentication and authorization), 1813/udp (accounting)) (Legacy/Cisco: 1645/udp (authentication and authorization), 1646/udp (accounting))
<br>A connectionless AAA protocol, commonly referred to as a network access server (NAS). Uses a client/server model to provide its services.

* **Terminal Access Controller Access Control System Plus** (TACACS+) (49/both)
<br>Another client/server AAA protocol that was developed by Cisco. The advantage is that authentication, authorization, and accountability are completely separated. 

* **OAuth**
<br>An open protocol that allows secure, token-based authorization on the Internet from web, mobile, and desktop applications in a simple and standard way. An example is that companies like Google use this to permit users to share information about their account with third-party apps or websites. This substitutes a token to your account to give to other websites, rather than giving them your password.

* **OpenID**
<br>A simple identity layer on top of OAuth 2.0. Allows clients of all types including mobile, JavaScript, and web-based clients to request and receive information about authenticated sessions and end users. Created for federated authentication that lets a third party authenticate users for you by using accounts you already have (e.g. sign in with Google).

* **Kerberos**
<br>A network authentication protocol for a client/server environment. Passes a symmetric key over an insecure network using the Needham-Schroeder symmetric key protocol. Built around the idea of a trusted third party called a key distribution server (KDS), which consists of an authentication server (AS) and a ticket-granting server (TGS). It is designed to work over the Internet through its use of very strong encryption that allows the client to authenticate to the server and the server to authenticate to the client. The steps are:
1. The user presents credentials and requests a ticket from the Key Distribution Server (KDS)
2. The KDS verifies credentials and issues a ticket-granting ticket (TGT)
3. The user presents a TGT and request for services to the KDS
4. The KDS verifies authorization and issues a client-to-server ticket
5. The user presents a request and a client-to-server ticket to the desired server
6. If the client-to-server ticket is valid, services is granted to the client

## Access Control Schemes
Access is the ability of a subject to interact with an object. These are some of the common schemes of providing access control.

* **Attribute-Based Access Control** (ABAC)
<br>Access control that is based on attributes, such as user attributes, object attributes, or environmental attributes.

* **Role-Based Access Control** (RBAC)
<br>Access control that attributes a role or roles to a user. In turn, the roles have the appropriate access already configured. 

* **Rule-Based Access Control** (RBAC again...)
<br>Use of objects, like ACLs, to determine if access should be granted. Admins create the rules.

* **Mandatory Access Control** (MAC)
<br>A security mechanism controls access to all objects, and individuals cannot change that access. This works by attaching a label to every subject and object, and only allowing users with that level of clearance or higher to view it. Think of this as military security classifications like Secret, Top Secret, etc.

* **Discretionary Access Control** (DAC)
<br>Access control that allows the owner of an object to decide who has access to that object. An example of this is the permission bits on files in Linux. 

* **Conditional Access**
<br>Uses "if, then" statements to grant access.

* **Privileged Access Management**
<br>The policies, procedures, and technologies for controlling access to privileged accounts. Enables logging on these accounts, and is designed to limit the attack surface that these accounts have. 

* **File System Permissions**
<br>Mechanisms and processes for preventing unauthorized access and alterations to files. Permissions control what a user is allowed to with objects on a system, and rights define the actions a user can perform on the system itself. Usually requires a functioning access control model, as well as a system to apply the permissions to the files. NTFS has permissions categories like: full control, modify, read & execute, list folder contents, read, and write. Linux permissions have read (4), write (2), and execute (1), at the owner, group, and everyone else levels. 

# Ch.25 - Public Key Infrastructure
## Public Key Infrastructure (PKI)
A PKI is made up of several components that work together to handle the distribution and management of keys. Keys are carried in a digital structure called a certificate. A certificate authority (CA) or registration authority (RA) manages certificates. The RA will require one to prove their identity, then they will be forwarded to the CA to issue a certificate. This is a third party trust model, because everyone does not really trust the person, but they do trust the CA. So if the CA can be verified, the key inside the certificate can be trusted.

* **Key Management**
<br>The activities that an organization must undertake to ensure that keys enable proper cryptography and do not have security issues. Most importantly, this involves keeping the private key safe.

* **Certificate Authority** (CA)
<br>The trusted authority that certifies identities and creates electronic documents (aka digital certificates) indicating that individuals are who they say they are. A digital certificate is an association between a subject's identity and a public key. The CA is made up of hardware, software, policies, procedures, and the people involved in validating identities and serving certificates. They operate with a certification practices statement (CPS), which are the steps the CA uses to verify identities, generate and manager certificates, and more. The certificate server is the actual services that issues the certificates. 

* **Intermediate CA** (Subordinate CA)
<br>Transfers trust between different CAs, and uses its higher CA as a reference.

* **Registration Authority** (RA)
<br>PKI component that accepts a request for a digital certificate and performs necessary steps of registering and authenticating the person requesting the certificate. These requirements differ based on the type of certificate being requested, and there are generally three classes of certificates. Class 1 only requires a name, email address, and physical address. Class 2 requires additional documents like a driver's license, passport, and/or company information. Class 3 asks for even more info, and sometimes requires a face-to-face meeting at the RAs office. 

* **Certificate Revocation List** (CRL)
<br>A list of serial numbers of certificates that have been revoked, and why. It is kept and updated by the CA. Must verify the authenticity of the person submitting the request for revocation to avoid a DoS. The CA protects it integrity through its use of digital signatures to sign the CRL.

* **Certificate Attributes**
<br>Based on the X.509 standard, which defines the fields of a certificate ([Wikipedia](https://en.wikipedia.org/wiki/X.509#Structure_of_a_certificate)). 

* **Online Certificates Status Protocol** (OCSP)
<br>A request and response protocol that obtains the serial number of the certificate being validated and reviews CRLs for the client. Uses a responder service to automatically report back to the client the status of the certificate in question.

* **Certificate Signing Request** (CSR)
<br>The actual request to a CA containing a public key and the requisite information needed to generate a certificate.

* **Common Name** (CN)
<br>A field in a certificate that is usually the FQDN for which the certificate is valid. For example, *.google.com. Also can include other elements like organization (O), location (L), state (S), and country (C). Also includes the Distinguished Name (DN) for both the requestor of the certificate (Subject DN) and the CA (Issuer DN). 

* **Subject Alternative Name** (SAN)
<br>An extension field used to indicate the FQDN, user principle name (UPN), or (in SSL certificates) other domains associated with that certificate (like mail.google.com). 

* **Expiration**
<br>A certificate is not necessarily on the same timeline as the key pair. Certificates are assigned a "valid from" and a "valid to" date. Once expired, a new certificate will need to be generated.

## Types of Certificates
* **End-Entity Certificates**
<br>Issued by a CA to a specific subject as an identity document for PKI.

* **CA Certificate**
<br>Can be self-signed in the case of a standalone or root CA. Or it can be issued by a superior CA in a hierarchical model. This would allow for a CA for each department.

* **Cross-Certification Certificates** (Cross Certificates)
<br>Used when independent CAs establish peer-to-peer trust relationships. Allows for the users of one CA to trust another CA.

* **Policy Certificates**
<br>A medium for policy information to be sent to PKI clients. Used in high-security environments.

* **Wildcard Certificates**
<br>A certificate that includes an asterisk in the domain, like *.google.com. Commonly used to extend SSL encryption to subdomains.

* **Code-Signing Certificates**
<br>A certificate designed for a specific purpose, in this case, to sign code. This is one of many special functions that certificates can be limited to. The certificate will store the info in the certificate denoting its limitations.

* **Self-Signed Certificates**
<br>When a CA signs its own certificate. When a root node is stood up, there is no higher node to sign its certificate, so it must self-sign.

* **Machine/Computer**
<br>Computer certificates are end-entity certificates for a machine. Used to tie a machine to a key to provide a means of authentication to the network.

* **E-mail**
<br>An e-mail certificate can be used for identity associated with e-mail. Also is an end-entity certificate.

* **User**
<br>A user certificate is an end-entity certificate that ties an identity to a user. Used in encrypted file systems (EFS, e-mail, and client authentications.

* **Root**
<br>A root certificate is the certificate that forms the initial basis of trust in the trust chain. These are self-signed, CA certificates. 

* **Domain Validation**
<br>A low-trust means of validation based on an applicant demonstrating control over a domain. Can be highly automated, but is generally not trusted due to a lack of interaction between the applicant and the CA.

* **Extended Validation** (EV)
<br>Used for HTTPS websites and software to provide a high level of assurance of the originator's identity. The difference is the additional information used to validate an entity's legal identity. Supports multiple domains, but no wildcards. 

## Certificate Formats
Best practice is to identify how your certificate is encoded and label it correctly.

* **KEY**
<br>A .key extension that can be used for public and private PKCS#8 keys. Encoded as binary DER or as ASCII PEM.

* **Distinguished Encoding Rules** (DER)
<br>One of the Abstract Syntax Notation One (ASN.1) encoding rules that can be used to encode any data object into a binary file. A .der file contains binary data and can be used for a single certificate.

* **Privacy-Enhanced Mail** (PEM)
<br>The most common format used by CAs when issuing certificates. It is Base64 encoded ASCII and begins with "-----BEGIN CERTIFICATE-----" and ends with "-----END CERTIFICATE-----". A .pem file can contain multiple keys, one after the other. PEM is also used in .cer, .crt, and .key files.

* **Personal Information Exchange** (PFX)
<br>A .pfx extension denotes a PKCS#12 file. It is a binary format for storing the server certificate, intermediary certificates, and the private key in one file. Typically used on Windows to import and export certificates and private keys.

* **CER**
<br>The .cer extension is a Microsoft alternative of UNIX's .crt. May be encoded as a binary DER or an ASCII PEM. If encoded the same, they can be safely interchanged. The .cer file is used as an SSL certificate format used by web servers to verify the identity and security of a website.

* **P12**
<br>A .pfx or .p12 file extension for a PKCS#12 file. It is a binary format for storing the server certificate, intermediate certificates, and the private key all in one encrypted file. Typically used on Windows to import and export certificates and private keys.

* **P7B**
<br>The .p7b or .p7c file is used for a PKCS#7 file. It is stored in Base64 ASCII. The file begins with "-----BEGIN PKCS7-----" and only contains certificates and chain certificates (intermediate CAs), not the private key. Supported by Microsoft Windows and Java Tomcat.

## Concepts
* **Online vs. Offline CA**
<br>A CA needs to be online to provide its services, but it is more secure to keep the CA offline when it is not needed. Objects like the CRL can be kept up to date by a validation authority approved by the CA.

* **Stapling**
<br>Process of combining related items to reduce communication steps. For example, in response to a request for a certificate, the server sends both the certificate and the OSCP responder information in one request. Maximizes efficiency and minimizes burden on the CA.

* **Pinning**
<br>Process of associated and saving a provided X.509 certificate OR public key. Reuse of a certificate or public key is called key continuity. This is a security mechanism because, if the initial exchange was secure but location has been moved (e.g. mobile device) then an attacker could insert themself if the exchange reoccurs on a less secure network. You can only pin the certificate OR the public key.

### Trust Models
<br>A construct of systems, personnel, applications, protocols, technologies, and policies that work together to provide a certain level of protection. When a trust relationship needs to be established between two CAs, each CA will register for a certificate and public key from the other CA. 

* **Hierarchical Trust Model**
<br>This model contains unidirectional branches down from a single root CA, to a few intermediate CAs, to more leaf CAs, and finally to the end-entities. Other intermediate and leaf CAs cannot trust one another, but they do trust the CA(s) directly above them.

* **Walking the Certificate Path** (In the Hierarchical Trust Model)
<br>When a user in another trust domain needs to communicate with another user in another trust domain, one user will need to validate the other's certificate. This means that each certificate all the way up for each user needs to be validated. This happens through verifying the digital signature through use of the issuer's public key. The certificate path is all the certificates up until the self-signed certificate. This method is not possible when communication outside of root CAs is required.

* **Peer-to-Peer Trust Model**
<br>In this model, there is no subordinate CA or established trust anchor. Each CA must certify the public key for each other, which then creates a bidirectional trust (cross certification). Does not scale well due to the nature that every CA must validate the public key of every CA. 

* **Hybrid Trust Model**
<br>One way is for companies to connect their hierarchical trust models with the peer-to-peer trust model. Another option is to implement a bridge CA, which is responsible for issuing cross-certificates for all connected CAs and trust domains. It is not a root CA or trust anchor, but it does generate and maintain the cross certification for connected environments.

### More Concepts
* **Key Escrow**
<br>A system where your private key is kept by both you and your third party. Addresses the issue of obtaining a key in the event that the key holder is unavailable. Can result in a lack of security.

* **Certificate Chaining**
<br>The certificate chain is the chain of trust from one certificate to another based on signing of the issuer, until the chain ends with a certificate that the user trusts. The certificates that sit between the presented certificate and the root certificate are called chain or intermediate certificates, where one of them would be the signer/issuer of the presented certificate. The chain terminates at the self-signed certificate at the root CA. 