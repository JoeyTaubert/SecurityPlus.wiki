# Ch.26 - Tools/Assess Organizational Security
## Network Reconnaissance and Discovery
Tools for network discovery.

* **tracert/traceroute**
<br>Tracert is a Windows command for tracing the route a packet takes over the network. Provides a list of the hosts, switches, and routers in the order the packet passes through them. Uses ICMP packets. On Linux, the command is traceroute. 

* **nslookup/dig**
<br>Nslookup can be used to make a DNS query for a specific address. Sometimes gives a nonauthoritative answer, which just means the result came from a cache rather than a DNS server. On Linux, the command is dig (Domain Information Groper). Dig is good for scripts and its output is easy to parse.

* **ipconfig/ifconfig**
<br>Command line tools to manipulate the network interfaces on a system. Can list interfaces, release/renew a DHCP lease, and can statically alter parameters. The ip command on Linux can be used to manipulate routing, devices, policy routing, and tunnels.

* **nmap**
<br>An open source port scanning tool. Nmap is used to discover what systems are on a network and the open ports and services on those systems. Can also do OS fingerprinting, finding rogue devices, and discovering services and application versions. Zenmap is a GUI interface for nmap. 

* **ping/pathping**
<br>Ping sends echo request to a designated machine to determine if communication is possible. Pathping is a TPC/IP-based utility that provides additional data. It does a tracert to start, then calculates loss information. 

* **hping**
<br>A TCP/IP packet creation tool that allows a user to craft raw IP, TCP, UDP, and ICMP packets from scratch. Can be used for port scanning, crafting ICMP packets, host discovery, etc. Can be used with scripting to create powerful programs like backdoors.

* **netstat**
<br>Used to monitor network connections to and from the system. netstat -a lists all connections and listening ports, whereas -at lists only active TCP, and -an lists only active UDP. 

* **netcat**
<br>A network utility for Linux that can act as a transmitter or receiver for connections and information. It can listen on a port and pipe any input it receives into a process. 

* **IP Scanners**
<br>A tool that scans an IP network and report on the status of the IP addresses. Nessus has IP scanning functionality.

* **arp**
<br>The arp command interfaces with the ARP cache on a system. Could be used to look for a spoofed entry, or just to see the contents of the cache for troubleshooting.

* **route**
<br>The route command works in Windows and Linux and provides information on the current routing parameters, and allows manipulation of those parameters. The ip route command can also be used to show any IP routing rules. 

* **curl**
<br>A rool for transferring data to or from a server without user interaction. Supports a lot of protocols, but commonly used to make GET requests to websites. 

* **theHarvester**
<br>A Python-based program for pen testers to gather information. It searches for publicly available information on employees, emails, and subdomains using search engines, PGP key servers, and Shodan databases.

* **sn1per**
<br>A Linux-based tool used by pen testers. It is an automated scanner that collects a large amount of information while looking for vulnerabilities. Uses a series of automated scripts to enumerate servers, open ports, find vulnerabilities, and can integrate with Metasploit for testing vulnerabilities. Sn1per can also brute force open ports, subdomains, and DNS systems, and do all of this against web apps as well. 

* **scanless**
<br>A command-line utility to interface with websites and can perform port scans. In this tool the source IP is actually that of the website being tested. This anonymizes the scan.

* **dnsenum**
<br>Dnsenum is a Perl script designed to enumerate DNs information. Can enumerate subdomains, MX records, and IP addresses. It can interface with Whois, which is a public record that identifies domain owners. DNS enumeration can be used to collect information like usernames, and Ip addresses of systems.

* **Nessus**
<br>A industry leading vulnerability scanner by Tenable. Has features for its scans such as user credentials, patch level testing, common misconfigurations, password attacks, etc. Can also complete system audits for PCI DSS, SOX and others. 

* **Cuckoo**
<br>A sandbox used for malware analysis. Can be used to test a file to determine what it does. Can report on system calls, API calls, network analysis, and memory analysis. 

## File Manipulation
Tools used to display and change content of files.

* **head**
<br>The head command is used to return the first lines of a file. Ex. head -5 file.txt

* **tail**
<br>The tail command is used to return the last lines of a file. Ex. tail -5 file.txt

* **cat**
<br>Short for concatenate, cat can be used to create and manipulate files. It is extra useful when piped into the more or less commands. An amount of lines can be specified by -n. Can also be used to combine files.

* **grep**
<br>A Linux utility to perform pattern-matching searches on file contents. Can also use regular expressions for pattern matching. 

* **chmod**
<br>A Linux command used for changing access permissions of a file.

* **logger**
<br>The logger command is used to add log file information to /var/log/syslog. It is a versatile way to make log entries. Ex. logger <message to put in the log>.

## Shell Script Environments
Different shells and scripting environments.

* **SSH**
<br>A cryptographically secured means of communicating and managing over an unsecured connection. Can be used to access shells.

* **PowerShell**
<br>A Windows-based task automation and configuration management framework, consisting of a command-line shell and scripting language. Very powerful for managing systems in the Enterprise.

* **Python**
<br>A computer language commonly used for scripting and data analysis. It supports objects, functional programming, garbage collection, and has a very large range of libraries that can be used to make functional programs. 

* **OpenSSL**
<br>A general purpose cryptography library that offers a wide range of cryptographic functions on Windows and Linux systems. It can: work with RSA and ECDSA keys, create CSRs, verify CSRs, create certificates, generate self-signed certificates, convert between encoding formats (DER and PEM) and container formats (PKCS12 and PKCS7), check certificate revocation status, etc.

## Packet Capture and Replay
Packet capture and replay tools. 

* **Tcpreplay**
<br>A tool and a suite of tools for editing and replaying previously captured network traffic. Can be used to test security systems through the use of crafted PCAPs. Also used to send network traffic to another machine.

* **Tcpdump**
<br>A tool for analyzing network packets from a network connection or a recorded file. Can be used to create packet captures, and perform filtering of input and output. 

* **Wireshark**
<br>The industry standard tool for analyzing network packets in a GUI. Allows to examine individual packets, monitor conversations, carve out files, etc. Has a command line tool called tshark that is scriptable. 

## Forensics
Forensics tools.

* **dd**
<br>Data dump, or dd, is a Linux tool used to convert and copy files. Generally used to create raw image files. This makes it a good tool for backing up drives, boot sectors, and other data. 

* **memdump**
<br>A utility program for dumping system memory into a standard output stream. Dumps the contents of /dev/mem. It should be dumped to a location off the machine it is being copied on, using something like netcat. 

* **WinHex**
<br>A hexadecimal file editor that is part of the X-Ways forensic suite. A hex viewer is useful for the ability to read any file, display contents of the file, convert between character sets and encoding, perform hash verification functions, and compare files. 

* **FTK Imager**
<br>FTK suite is a suite of forensic programs provided by AccessData. FTK Imager is used to capture a forensic image of a hard drive. 

* **Autopsy**
<br>AN open source suite of forensic tools developed by Brain Carrier that can perform almost all digital forensic functions. 

## Other Tools and Concepts
* **Exploitation Frameworks**
<br>Toolsets designed to assist hackers with exploiting vulnerabilities on a system. A popular example of this is Metasploit. 

* **Password Crackers**
<br>Tools used by hackers to find weak passwords. They work using dictionary lists and brute force methods. 

* **Data Sanitization**
<br>Tools used to destroy or purge data on a system. One method of this would be to encrypt the disk and destroy the key, other methods are to constantly reformat the disk. The objective is to make the data no longer recoverable.

# Ch.27 - Incident Response Policies, Processes, and Procedures
* **Incident Response Plans**
<br>An incident response plan describes the steps an organization performs in response to any situation determined to be abnormal in the operation of a computer system or network. Two factors play a role in the level of response: the criticality of information impacted and impact on operations. 

## Incident Response Process
The set of actions security personnel perform in response to a triggering event. May also involve disaster recovery. There are six phases.

* **Preparation**
<br>This phase occurs before an incident. It is all of the tasks needed to be organized and ready to respond to an incident. Examples are ensuring that the correct events are being logged, reporting of potential incidents is happening, and people are trained with respect the the IR process and their responsibilities. 

* **Identification**
<br>The phase where a team member suspects that a problem is bigger than an isolated incident and notifies the incident response team for further investigation. This is where the decision is made whether or not to invoke the IR process. 

* **Containment**
<br>The first step of responding to an incident is preventing its spread. Containment is the set of actions taken to constrain the incident to a minimal number of machines. In many cases, this requires understanding the root cause of what has happened.

* **Eradication**
<br>Eradication is the process of removing the problem from impacted machines. In many cases, this means rebuilding a clean machine. A key part of this step is preventing reinfection. This step is fairly easy for virtual machines. 

* **Recovery**
<br>The process of returning an asset to its business function and restoring normal business operations. 

* **Lessons Learned**
<br>A collection of action items used to address and correct the weaknesses that led to the incident. This process documents what went wrong and allows the incident response process to be examined to see if it was successful.

## Exercises
Processes for testing the incident response plan and process.

* **Tabletop**
<br>A tabletop exercise is designed for the participants to walk through all steps of a process to ensure all steps are covered properly. Used to identify gaps and validate that the plan is functional. Should be repeated after major changes and personnel turnover. 

* **Walkthroughs**
<br>A process that examines the actual steps that take place in a process or event. In this process, one party explains or demonstrates a task, while another party observes. The observer is looking to make sure the task is completed in compliance with policies, and that the objective is being completed correctly. 

* **Simulations**
<br>An approximation of the operation of a process or system that is designed to represent the actual system operations. Simulations are used during an exercise in places where it is not practical to replicate a complex element. 

## Attack Frameworks
These frameworks provide a roadmap of the types and sequences of actions that are used when attacking a system. 

* **MITRE ATT&CK**
<br>This framework is a comprehensive matrix of attack elements, including the tactics, techniques, and procedures (TTPs) used by attackers. Used by both attackers and defenders. 

* **The Diamond Model of Intrusion Analysis**
<br>A cognitive model used by the threat intelligence community to describe a specific event. It has four characteristics, adversary, infrastructure, capability, and victim. 

* **Cyber Kill Chain**
<br>A model developed by Lockheed Martin as a military form of engagement framework. It has a series of steps that attackers use during a cyberattack: reconnaissance, weaponization, delivery, exploitation, installation, command and control, action on objective. 

## Other Incident Response Concepts
* **Stakeholder Management**
<br>Stakeholders are parties that (usually) have a financial interest in an organization, and the outcome of that business may affect them. Stakeholder management defines tasks like involving corporate legal, communications, cooperation with regulators, customer support elements, etc, as it relates to stakeholders in the company.

* **Communication Plan**
<br>Part of the operational plan of an incident, and involves planning who will talk for the incident response team, how information flows, who needs to be involved, and other internal communications tasks. Also relates to the reporting requirements around industry, regulatory, and statutory requirements. 

* **Disaster Recovery Plan** (DRP)
<br>Defines the data and resources necessary and the steps required to restore critical organizational processes. Systems and information that is needed for business operations gets priority, both physical and logical. Answers the who, what, when, where, why, how for recovering all critical functions. This also feeds into a document called a business impact assessment (BIA). 

* **Business Continuity Plan** (BCP)
<br>The planning and advanced policy decisions to ensure the business continuity objectives are achieved during times of disarray. The main difference from a DRP is the focus. A BCP is not about restoring business as usual, but restoring essential operations. It describes what is needed in order for the business to continue to operate in the short term. 

* **Continuity of Operation Planning** (COOP)
<br>Used to determine which subset of normal operations needs to be continued during periods of disruption. This plan requires collaboration between the business, which communicates what operations are needed, and the IT team, which translates this into the infrastructure. 

* **Incident Response Team**
<br>A cyber incident response team (CIRT) is composed of personnel who are designated to respond to an incident. These are the people that respond when the incident response plan and process is initiated. Usually involves a team lead in management, subject matter experts (SMEs) for each system involved, and even some IT personnel for each system. Also involves a dedicated communicator. Part of the incident response plan is to designate roles and responsibilities for these people. 

* **Retention Policies**
<br>Data retention is the storage of data records, and the determination of how long certain records should be stored for. Also involves the form that the data should be stored in, encrypted or unencrypted, online or offline, etc. In some cases, legal or governmental regulations apply to data, such as PHI.

# Ch.28 - Investigations
Utilizing appropriate data sources to support an investigation.

* **Vulnerability Scan Output**
<br>Provides information as to the systems that are running, any additional services that are listening on the network, and what the known vulnerabilities are against each system and service.

* **Protocol Analyzer Output**
<br>Aka packet sniffer, network analyzer, or network sniffer. These products will provide information on all of the traffic passing over a specific point of the network. This can be helpful for detecting intrusions, capturing traffic during an incident, looking for evidence of botnets, Trojans, or infected systems, looking for unusual traffic, and testing encryption. Also useful to a network admin for diagnosing issues with networks. 

## SIEM Dashboards
A SIEM allows you to identify, visualize, and monitor trends via alerts and a dashboard. This can be information on a user and their actions, as well as other network activity. 

* **Sensors**
<br>Devices that provide security data into the security datastore. Sensors must be placed in the correct location to collection information. Important to understand the objective of gathering the data, as well as how data flows in the network.

* **Sensitivity**
<br>The quality of being quick to detect or respond to slight changes, signals, or influences. This involves balancing between false positives and false negatives.

* **Trends**
<br>A series of data points that indicate a change over time. For example, if you tend to get 20 incorrect logins per day, but it jumps to 1,000, this trend can be recorded and alerted on.

* **Alerts**
<br>The primary method of communication between the SIEM and system operators. Alerts are better if they provide more information. 

* **Correlations**
<br>The process of establishing a relationship between two variables. Event correlation logs are useful because they can be used to identify malicious activity across devices that may usually go unnoticed.

## Log Files
A primary source of information during an investigation. This can include data such as self-health checks, error-related data, operational metadata, and so on. 

* **Network**
<br>Logs from devices like firewalls, routers, load balancers, and switches, will provide information as to what is happening on a network. These logs generally have a duplication issue if a packet is passing through multiple of these devices, generating the same log over and over. 

* **System**
<br>Operating system logs of what actions have been performed on a system. 

* **Application**
<br>Logs generated by applications themselves as they run. 

* **Security**
<br>Security logs are kept by the OS for metadata associated with security operations. This Can include info like system startup, system shutdown, permission failures, logins and failed logins, new process creation, and more. 

* **Web**
<br>Web logs can be set up to record the activity of received requests and responses. This can help to identify when an attack is occurring.

* **DNS**
<br>Logs for DNS requests and responses. Can reveal malware calling out to its C2 server, data transfers to non-company locations, and general activity to places that systems should not be communicating with. 

* **Authentication**
<br>Information about successful and failed authentication attempts. Commonly found in system security logs, but can come from other sources as well, such as MFA services.

* **Dump Files**
<br>Copies of what was in memory at a point in time, usually when a failure has occurred. Can contain sensitive info like passwords, cryptographic keys, etc. These files should not be persistent, because it would allow attackers to grab the file. 

* **Session Initiation Protocol Traffic** (SIP Traffic)
<br>SIP is a text-based protocol for signaling voice, video, and messaging applications over IP. These traffic logs capture details associated with the communication in Common Log Format (CLF). 

## More Logging Concepts
* **Syslog/Rsyslog/Syslog-ng**
<br>Syslog stands for System Logging Protocol. Used as a specific server that logs are sent to. Rsyslog is an open source extension of the functionalities of syslog. Syslog-ng is another open source extension of the functionalities of syslog, that can tag, classify, and correlate traffic in real time. 

* **Journalctl**
<br>Log files for services launched by the systemd daemon. 

* **NXLog**
<br>A multiplatform log management tool designed to assist in the use of log data during investigations. Can enrich logs through context-based lookups, correlations, and rule-based enrichments. Can also act as a log collector, forwarder, aggregator, and investigative tool for logs from many applications. 

* **Bandwidth Monitors**
<br>Utilities designed to measure network bandwidth utilization over time. Can log this data to provide a historical record of network congestion problems.

## Metadata
Data about data. From a file perspective, it contains information about the file. Metadata is created when certain events occur, such as plugging in a USB device. 

* **E-mail**
<br>When it comes to email, metadata usually makes up half of the message. This data is placed in the header of the message. It includes routing information, the sender, receiver, timestamps, subject, and other information related to the delivery of the message. Includes information for handling of the email between mail user agents (MUAs), mail transfer agents (MTAs), and mail delivery agents (MDAs). Some of the important data is:
* From - Where the message came from (can be spoofed easily)
* To - The receiving end of the email, not always the recipients email address
* Subject - Set by the sender in the email
* Date - The date and time when the email was written
* Return-Path - Aka "Reply-To." This is the address that a reply to the email will be sent to
* Delivery Date - The timestamp when the email client receives the email
* Received - Shows the servers an email has gone through, read from bottom (server the email originated from) to top (final destination server).
* DKIM Signature and Domain Key Signature - DomainKeys Identified Mail and, along with the domain key signature, is part of an email signature identification system
* Message-ID - A combination of unique letters and numbers created when the email was originally written
* MIME-version - Internet standard for extending the functionality of an email to include videos, images, and other files. Encoded in Base64
* Content-type - Tells you whether the email is written in plaintext or HTML
* X-Spam status - A score of the email that, if exceeded, will mark the email as spam
* X-Spam level - Based on the score of the previous field, represented with asterisks
* Message body - The actual message

* **Mobile**
<br>Mobile devices generate a lot of metadata. Some of this includes when a call or text was made, whether it was an incoming or outgoing transmission, duration of the call or text message, phone numbers of senders or recipients, Wi-Fi access points, GPS data, if the device has a camera, and EXIF data. 

* **Web**
<br>Comes in the form of metadata on a website and metadata stored by a browser. Has information from browsing history to the client used to browse. 

* **File**
<br>Comes in the form of system and application metadata. File metadata has info about who has accessed a file, and the timestamps associated. Application metadata is part of the file data, and can include many different fields, depending on the file extension. For example, a JPEG file stores metadata in an EXIF form. It is a standard metadata form that includes: original filename, capture and last edited date and time, GPS location coordinates, a small thumbnail of the original image, authors name and copyright details, compass heading, device information like manufacturer and model, and camera information like lens type, focal range, shutter speed, and flash settings. 

## NetFlow/sFlow
NetFlow and sFlow are protocols that are designed to capture information about packet flows as they traverse a network. NetFlow was developed by Cisco. Data is generated by network devices, then shipped off to a data collector as metadata. sFlow stands for sampled flow, and does statistical sampling. 

* **Internet Protocol Flow Information Export** (IPFIX)
<br>An IETF protocol that provides a central monitoring station with information about the state of a network. It is a push-based protocol, meaning data is sent to the device with no expectation of a response.

# Ch.29 - Mitigation Techniques and Controls
## Reconfigure Endpoint Security Solutions
Endpoint security solutions are controls that can mitigate the risk at the endpoint. Can be part of the operating system or work with the operating system to alter behaviors to enforce rules. Two common mechanisms are software restrictive policies and user account level control. The first provides control over what applications and executables can be run. The latter provides granular control over which users can execute which programs. 

* **Application Approved List**
<br>Consists of a list of allowed applications, like whitelisting. Can employ methods like checking hash values to identify the program. Can get more complicated in a larger environment.

* **Application Blocklist/Deny List**
<br>A list of applications that are not allowed to run, like backlisting. Impossible to use against dynamic threats.

* **Quarantine**
<br>A concept where, due to uncertainty, a file is moved into quarantine instead of being outright deleted. This allows for the removal of the specific file to be easily undone, while keeping the file disabled in the meantime. 

## Configuration Changes
Protecting a system from unauthorized configuration changes is paramount to security.

* **Firewall Rules**
<br>A set of rules that are enforced on the traffic attempting to pass through. These rules can be inbound or outbound, and can be simple or more complex. 

* **MDM**
<br>A collective and unified set of protection elements enforced for mobile devices. This includes things like device locking with a good password, encryption of data on the device, inactivity locks, remote locking capability, and remote wipe capability (automatic if too many failed password attempts).

* **DLP**
<br>Technology employed to detect and prevent transfers of data across an enterprise. Can be tuned to detect account numbers, secrets, personal information, etc, in files crossing the network. This allows the system to block the transfer. This protection can also be extended to endpoints, to monitor and track any sensitive information from accidental release.

* **Content Filter/URL Filter**
<br>Used to limit specific types of content across the Web that is presented to users. Commonly employed to block sites that are not work related. 

* **Update or Revoke Certificates**
<br>When it comes to certificates, it is most important that users can trust the certificate chain, as any issues can cause major problems. Certificates that are getting close to the expiry date should be renewed. Certificates should also be periodically checked to make sure they have not been revoked.

## More Mitigation Techniques
* **Isolation**
<br>Use of networking protocols to limit access to different parts of a network. Can be used to enforce trust boundaries, but also comes into play from an incident response perspective so infections do not spread to clean machines.

* **Containment**
<br>An incident response concept that involves the actions needed to limit the potential damage. Achieved through network segmentation, quarantining unauthorized elements, or changing system configs. 

* **Segmentation**
<br>Also known as enclaves, these are like gated communities in a network. They are logically separated areas that have special specifications for accessing that area. 

## Secure Orchestration, Automation, and Response (SOAR)
Systems that can take data, like SIEM data, and assist in the creation of runbooks and playbooks. Can automate data gathering and initiate threat response.

* **Runbooks**
<br>A series of action-based conditional steps to perform specific actions associated with security automation. Usually involves steps like data harvesting and enrichment, threat containment, alerts and notifications, etc. System focused.

* **Playbooks**
<br>A set of approved steps and actions required to successfully response to a specific incident or threat. Can come in the form of a checklist of actions a security team will make, from technical requirements to personnel requirements, and legal/regulatory requirements. Playbooks look to get approval for certain steps ahead of time so that an active event can be addressed quicker. Business process focused.

# Ch.30 - Digital Forensics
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

* ****
<br>

* ****
<br>

* ****
<br>

* ****
<br>