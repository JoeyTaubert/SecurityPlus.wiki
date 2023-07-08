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

# Ch.19 - Secure Network Design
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