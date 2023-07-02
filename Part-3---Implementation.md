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

## IPSec
A suite of protocols for securely exchanging packets at the network layer. Provides services such as access control, connectionless integrity, traffic-flow confidentiality, rejection of replayed packets, data encryption, and data origin authentication. Can be used in transport or tunnel (see below). Has three modes of connection: host-to-server, server-to-server, and host-to-host. Also utilizes security associations (SAs) to describe a unidirectional combination of a specific algorithm and key selection.  

* **Authentication Header/Encapsulated Security Payload** (AH/ESP)
<br>Can be used separately or in combination. AH is added to the IP datagram to provide integrity and authenticity of the data's origin. ESP provides security for the higher-level portion of the packet only, providing confidentiality. 

* **Transport/Tunnel**
<br>Transport mode encrypts only the data portion of a packet, which would allow an attacker to see the original IP header. Tunnel mode will encrypt the source and destination IPs along with the data. However, this can only be used between IPSec servers or routers.

## More Secure Protocols
* **Post Office Protocol/Internet Message Access Protocol** (POP3/IMAP4) (110/tcp, 995/tcp (secure)) (143/tcp, 993/tcp (secure))
<br>POP allows a client to download mail to the local machine. IMAP expands on this by allowing clients to retrieve email to multiple devices. 

* **Simple Mail Transfer Protocol** (SMTP) (25/tcp, 587/tcp, 465/tcp (secure))
<br>Typically used for clients to transmit emails to the mail (relay) server. Port 25 is used between servers, port 587 and port 465 are used when a client is involved.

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