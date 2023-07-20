# Questions I Get Wrong

## Ports and Services
<br>21/tcp - FTP
<br>22 - SSH/SFTP/SCP
<br>23 - Telnet
<br>25/tcp - SMTP (587 secure)
<br>53 - DNS
<br>67/68 - DHCP
<br>69/udp - TFTP
<br>80/tcp - HTTP (443 secure)
<br>88 - Kerberos
<br>110 - POP3 (995 secure)
<br>119/tcp - NNTP 
<br>135 - RPC/DCOM-scm
<br>137-139 - NetBIOS
<br>143 - IMAP (993 secure)
<br>161 - SNMP
<br>162 - SNMPTRAP
<br>389 - LDAP (636 secure)
<br>445 - SMB
<br>514/udp - Syslog (6514 secure)
<br>860/tcp - iSCSI (3260 listening)
<br>989/990/tcp - FTPS
<br>1433/tcp - MS-sql-s
<br>1812/1813/udp - RADIUS
<br>1701/udp - L2TP
<br>1723 - PPTP
<br>3225 - FCIP
<br>3389 - RDP
<br>3868/tcp - Diameter
<br>5004 - SRTP

## Cryptographic Algorithms and Types
### Symmetric
<br>AES
<br>DES
<br>RC4
<br>Twofish
<br>Blowfish

### Asymmetric
<br>Diffie-Hellman
<br>ECC
<br>RSA

## Hashing Algorithms
NTLM - 128-bit fixed output
MD5 - 128-bit fixed output
SHA-1 - 160-bit fixed output
RIPEMD - 160-bit fixed output
SHA-2 - 256-bit fixed output


## Concepts

### DLL Injection
<br>Code injection into a specific library, or loading a library.

### Maneuver
<br>A threat hunting concept where you think like a malicious user to identify IoCs. 

### SOAR
<br>Includes threat and vulnerability management, security incident response, and security operations automation.

### Preventing URL Redirection
<br>Browsers commonly display the full URL to attempt to limit its usefulness to phishing attacks. 

### Counter Mode (Cryptography)
<br>Turns a block cipher into a stream cipher.

### CER
<br>Crossover error rate. It is when FAR and FRR are equal, which means the biometric system is consistent.

### Serverless Architecture
<br>Does not require an admin (provider managed). Scales up and down as needed. Not ideal for complex applications.

### Revoking a Self-Signed Certificate
<br>A self-sign certificate can be revoked by removing the certificate from the list of whitelisted certificates from each machine that trusts it.

### OCSP
<br>Online Certificate Status Protocol, used to verify if a certificate has been revoked or not.

### Hashing in a DB
<br>Primarily used to decrease the time it takes for indexing and retrieval.

### SAE
<br>Helps prevent brute-force attacks against keys by forcing attackers to interact with the network before each authentication attempt. WPA3.

### dnsenum
<br>Tool that can execute various DNS related tasks, such as retrieving A records, nameservers, MX records, executing zone transfers, see Google searches for hosts and subdomains, and reverse lookups for network ranges.

### Seven Major Impact Categories
<br>Data loss, data breaches, data exfiltration, identity theft, financial, reputation, availability loss.

### EV Certificates
<br>Extended validation certificates are only able to be issued by certain CAs. They ensure the certificate is being issued to the accurate legal entity.

### Certificate Stapling
<br>A process that enables the server presenting a certificate to efficiently verify its revocation status through the OSCP (Online Certificate Status Protocol). This includes the OSCP response with the certificate handshake. 

### route command
<br>route is a Windows command that allows you to make changes to the routing table. The -p flag will make the route persistent between boots. 

### Provenance
<br>A term that refers to the custody chain, ownership, acquisition, and collection of forensic artifacts. 

### Functional Recovery Plan
<br>Unlike a broader DR plan, a functional recovery plan concentrates on particularly technical business function that would need to be reinstated quickly in the event of a disaster. 

### Data Roles
<br>Privacy Officer - 
<br>Data Owner - 
<br>Data Controller - 
<br>Data Steward/Custodian - 
<br>Data Processor -  

### Separation of Duties
<br>Concept of needing two or more people to complete a task.

### SPI
<br>Sensitive Personal Information includes things like race, ethnicity, etc. Includes information that does not identify an individual, but is related to them and could cause harm if released.

### DaaS (VDI)
<br>Desktop as a Service. When a fully virtualized desktop environment is delivered through the cloud.

### Retinal Scan
<br>Uses infrared light to scan the blood vessels in the eye.

### SAML Transactions and SPs
<br>When a SAML transaction occurs, resources are requested from an SP, which then will establish a trust relationship with the IdP (identity provider) so that the SP can trust the user without directly authenticating. Used in conjunction with SOAP (Simple Object Access Protocol), which is more secure than REST. 

### Hybrid Attack
<br>An attack that uses concepts from a dictionary attack (words) and concepts from a brute force attack (001, 002, etc) to crack a password.

### Detection
<br>Anomaly-based  - defining an expected outcome or pattern to events and then identifying any events that do not follow these patterns
<br>Behavior-based - the engine is trained to recognize baseline traffic or expected events associated with a user account or network device
<br>Heuristic-based - determines whether several observed data points constitute an indicator and whether related indicators make up an incident depending on a good understanding of the relationship between the observed indicators