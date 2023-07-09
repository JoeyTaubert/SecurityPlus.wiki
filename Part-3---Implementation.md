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
<br>Implementation of FTP over a TLS channel.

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
A suite of protocols for securely exchanging packets at the network layer. Provides services such as access control, connectionless integrity, traffic-flow confidentiality, rejection of replayed packets, data encryption, and data origin authentication. Can be used in transport or tunnel (see below). Has three modes of connection: host-to-server, server-to-server, and host-to-host. Also utilizes security associations (SAs) to describe a unidirectional combination of a specific algorithm and key selection.  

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
<br>A set of protocols developed to securely exchange layer 3 packets. Once a connection is established, it is possible to tunnel across lower layers. IPSec was designed to provide access control, connectionless integrity, traffic-flow confidentiality, rejection of replayed packets, data security (encryption), and data-origin authentication. See [IPSec]() above for more.

* ****
<br>

* ****
<br>

* ****
<br>

* ****
<br>

* ****
<br>

* ****
<br>

* ****
<br>

* ****
<br>

# Ch.20 - Wireless Security
* ****
<br>

# Ch.21 - Secure Mobile Solutions
* ****
<br>

# Ch.22 - Implementing Cloud Security
* ****
<br>

# Ch.23 - Identity and Account Management Controls
* ****
<br>

# Ch.24 - Implement Authentication and Authorization
* ****
<br>

# Ch.25 - Public Key Infrastructure
* ****
<br>