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
* ****
<br>

# Ch.29 - Mitigation Techniques and Controls
* ****
<br>

# Ch.30 - Digital Forensics
* ****
<br>