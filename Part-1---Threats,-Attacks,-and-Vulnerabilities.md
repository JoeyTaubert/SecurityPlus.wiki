# Ch.1 - Social Engineering Techniques
## Types of Social Engineering Techniques
* **Phishing**
<br>A type of social engineering in which an attacker attempts to obtain sensitive information from users by masquerading as a trusted entity in an e-mail or instant message.

* **Smishing**
<br>A variation of phishing that uses Short Message Service (SMS) on victim's cell phones.

* **Vishing**
<br>A variation of phishing that uses voice communications to obtain sensitive information.

* **Spear Phishing**
<br>A phishing attack that targets a specific person or group of people with something in common.

* **Whaling**
<br>An attack on a high-value target such as a C Suite executive. Whaling attacks can include spear phishing.

* **Spam**
<br>Bulk, unsolicited email.

* **Spam over Instant Messaging** (SPIM)
<br>Spam delivered via instant messaging.

* **Dumpster Diving**
<br>The process of going through someone's trash in hopes of finding valuable information that might be used in a penetration attempt.

* **Shoulder Surfing**
<br>When the attacker directly observes the victim entering sensitive information on a form.

* **Pharming**
<br>Misdirecting users to a fake website that has been made to look official. Used in phishing and DNS poisoning.

* **Tailgating** (Piggybacking)
<br>Following closely behind a person who has just used their own access card or PIN to gain physical access to an area.

* **Prepending**
<br>Generally, this is adding content as a prefix, such in coding or automated processes. When used in social engineering, it is supplying information that an individual will act upon.

* **Pretexting**
<br>Social engineering in which the attacker crafts a narrative to influence the victim, and gain their trust so they will give up information.

* **Identity Fraud**
<br>Use of fake credentials to appear as another person in order to deceive victims.

* **Invoice Scams**
<br>Use of a fake invoice in attempt to collect payment for things that have not been ordered.

* **Credential Harvesting**
<br>Involves the collection of usernames and passwords, usually found in the form of phishing.

* **Reconnaissance**
<br>Methods used to gain information prior to an attack.

* **Hoax**
<br>Instructing users to take action on something when none is needed. Usually instructs users to "spread the word."

* **Third-Party Authorization**
<br>Involves an attacker approaching the victim with something that would be seen as normal, using the guise of a project in trouble (or something similar), and name drops a known high-level figure that is unreachable at the moment. 

* **Watering Hole**
<br>When attackers infect a website with malware. When victims visit the site, they may become infected with malware.

* **Typosquatting** (URL hijacking, fake URL, binderjacking)
<br>Involves attackers registering domains that are common typos of popular websites.

* **Influence Campaigns**
<br>Publishing material selectively in order to influence people's perception of a topic (think Temu).

## Reasons for Effectiveness
* **Authority**
<br>If an attacker is able to convince the victim of their authority, they can usually get them to act in a particular way.

* **Intimidation**
<br>Use of communication that builds an expectation of superiority, or use of threats.

* **Consensus**
<br>A group-wide decision.

* **Scarcity**
<br>A good example is when a company states there is only X of an item left in stock.

* **Familiarity**
<br>Building a sense of familiarity to build trust.

## Defenses
* **Processes**
<br>Training and awareness. 
<br>Requiring employees to ask for ID before engaging or holding the door. 
<br>2FA, especially phishing resistant MFA (requirement to verify a code before approving)
<br>Multiple layers of defenses (Defense-in-depth)

# Ch.2 - Type of Attack Indicators
## Malware
<br>Software designed for a nefarious purpose, such as causing damage to a system, create a backdoor, etc.

* **Ransomware**
<br>A type of malware that performs an action to extract a ransom from the user. Typically a worm that is completely automated.

* **Trojan**
<br>A piece of software that appears to do one thing (and may do that thing), but hides other functionality. 

* **Worms**
<br>Code that does not need to attach itself to something else in order to infect a network or system to self-propagate. May not need human interaction.

* **Virus**
<br>Code that relies on attaching itself to something or requires human interaction to self-propagate. 

* **Fileless Virus**
<br>A virus that runs only in memory. Powering down the device can remove these viruses.

* **Potentially Unwanted Program** (PUP)
<br>Programs that may have adverse effects on a computer's security or privacy. Usually comes from third-party download sites that bundle adware or spyware into a product.

* **Command and Control**
<br>Servers used by hackers to control malware and bots/botnets. 

* **Bots**
<br>A piece of software that performs some task under the control of another program. 

* **Botnet**
<br>A series of bots controlled as a group to achieve the goal of the hacker. 

* **Crypto-malware**
<br>Malware that uses the infected host's resources to mine cryptocurrency. 

* **Logic Bomb**
<br>A piece of code that is dormant until a certain event triggers its activation. If the event is a date, this is called a **time bomb**.

* **Remote-Access Trojans** (RATs)
<br>A toolkit designed to hide the capability to gain unauthorized access to a target system. Can collect data like spyware, but can also inject malware.

* **Rootkits**
<br>A form of malware specifically designed to modify the operation of the operating system to enable nonstandard functionality. Types: firmware, virtual, kernel, library, and application level. [www.antirootkit.com](https://www.antirootkit.com/)

* **Backdoors**
<br>Programs that attackers install after gaining unauthorized access to a system to ensure their foothold. Also can be present in applications.

## Password Attacks
* **Spraying**
<br>Uses a limited number of commonly used passwords against a large number of accounts.

* **Dictionary**
<br>Use of password-cracking software that utilizes a list of dictionary words. Usually includes rules for substituting numbers and symbols.

* **Brute Force**
<br>Use of password-cracking software that tries every possible password combination. Can also be used against a password hash.

* **Offline** (Brute Force)
<br>A brute force attack against a stolen password file containing hashes. 

* **Online** (Brute Force)
<br>A brute force attack occurring in real time against a system.

* **Rainbow Tables**
<br>Precomputed tables of hash values associated with passwords.

## Physical Attacks
* **Malicious USB Cable**
<br>Embedded electronics within a cable that may deliver malware, enable WiFi, or serve another malicious functionality.

* **Card Cloning**
<br>Copying information stored on a card (magnetic strip, NFC chip, etc), which will enable a clone to be created.

## AI Attacks
* **Adversarial AI**
<br>Use of AI to evade defenses.

* **Tainted Training Data for Machine Learning**
<br>When an attacker deliberately manipulates the training data set in order to introduce holes in the machine learning model.

## Cryptographic Attacks
* **Birthday**
<br>Phenomenon that in a large group of people, two of them are bound to be using the same password.

* **Collision**
<br>Where two different inputs yield the same output in a hash function.

* **Downgrade** (SSL/TLS)
<br>When an attacker takes advantage of backwards compatibility to downgrade security to a lower or nonexistent state.

# Ch.3 - Application Attack Indicators
## Cross-Site Scripting
* **Non-Persistent XSS** (Reflected)
<br>When the injected script is immediately executed by the web server to generate a desired response.

* **Persistent XSS**
<br>When the script is stored on the web server or database so it can be accessed by other legitimate users.

* **DOM-Based XSS**
<br>Takes advantage of the user's browser to store malicious code in the DOM environment.

## Injection Attacks
* **Structured Query Language** (SQL)
<br>Injecting code into a query in order to return a true statement that will provide data. Thwarted by stored procedures.

* **Dynamic-Link Library** (DLL)
<br>Process of planting a malicious DLL file so that an application will load the code to exploit a vulnerability.

* **Lightweight Directory Access Protocol** (LDAP)
<br>Applications sometimes build LDAP requests based on user input, which opens opportunity for an attacker to access the directory system.

* **Extensible Markup Language** (XML)
<br>XML is commonly used in web apps, and injection attacks can alter configurations, data streams, and outputs.

## Replay Attacks
* **Replay Attacks**
<br>Capturing a valid conversation, and then replaying those packets to the server in hopes of receiving a valid output.

* **Session Replay**
<br>Attempting to recreate the conversation between a client and a webserver by intercepting and reissuing the requests (think MITM).

## Request Forgery
A class of attack where a user performs a state-changing action on behalf of another user.

* **Server-Side Request Forgery**
<br>When an attacker sends requests for a server to make on their behalf. Exploits the trust between a server and a client.

* **Cross-Site Request Forgery** (XSRF)
<br>Usually occurs when a user has already authenticated and has an active session. An attacker could submit a malicious request that, to the server, looks like it is coming from the legitimate active session. Defend this by using random XSRF tokens.

## Driver Manipulation
Attacks on a system by swapping legitimate drivers with malicious drivers. 

* **Shimming**
<br>The process of putting a layer of code between the driver and the OS. This may change the function of the driver without changing the driver itself.

* **Refactoring**
<br>The process of restructuring existing computer code without changing its external behavior. Usually used to improve driver function, but can be used by an attacker to add functionality while maintaining the original functions.

## Other Attacks
* **Pointer/Object Dereference** 💡
<br>A pointer is a reference to a memory location used by computer languages. Dereferencing a pointer is how the value at the memory location is accessed.

* **Directory Traversal**
<br>These attacks are denoted by encoded symbols for "../.." to move up the directory structure. Can be combined with command injection to change the location that a command executes in.

* **Buffer Overflow**
<br>When the input buffer that is used for a program input is overwritten with data that is larger than the buffer can hold. Can have effects ranging from system crash to code execution.

* **Race Conditions**
<br>Idea of multiple inputs attempting to influence an output. An example would be when two processes are attempting to alter the same object. 

* **Improper Error Handling**
<br>Errors should be processed in a secure manner. Attackers will attempt to move a process from normal operation into exception handling to attempt to reveal information.

* **Improper Input Handling** (Input Validation)
<br>The idea that all inputs are considered hostile and should be checked against expected inputs.

* **Integer Overflow**
<br>A programming error that occurs when attempting to store an integer within a variable that is too small to hold it. This can change the integer within the variable in a variety of ways (max the value, make it negative etc.).

* **Application Programming Interface (API) Attacks**
<br>APIs are used to feed data between an application and its service. Attackers can target the API by manipulating inputs.

* **Resource Exhaustion**
<br>The act of utilizing all of a system's resources, usually either capacity or memory, to induce failure.

* **Memory Leak**
<br>A result of memory mismanagement. Memory should be assigned, and then reclaimed when no longer needed (think garbage collector). 

* **Secure Sockets Layer (SSL) Stripping**
<br>A MITM attack where the attacker intercepts an initial connection to an HTTPS site, and redirects it to an HTTP site. This allows the attacker access to the conversation, while almost unnoticeable to the user. (TLS 1.2 and 1.3 protect against this)

* **Pass the Hash**
<br>When a password hash is captured and then injected into a process that is looking for a password hash for authentication. 

# Ch.4 - Network Attack Indicators
## Wireless
An enticing attack vector due to the removal of a physical barrier.
* **Evil Twin**
<br>Utilizes an AP owned by an attacker with very strong antenna in an effort to look like a better connection than the legitimate AP. Also can jam legitimate signals.

* **Rogue Access Point**
<br>An AP usually placed on an internal network (without the owners permission) that will steal a user's credentials and provide them to the real AP. 

* **Bluesnarfing**
<br>Stealing Bluetooth information that has been received by a device.

* **Bluejacking**
<br>Sending unauthorized messages over Bluetooth to Bluetooth enabled devices.

* **Disassociation**
<br>Stem from the de-authentication frame present in the 802.11 standard for wireless communications. Designed to disassociate a host from the WAP. The attacker just needs the MAC of the victim's host.

* **Radio Frequency Identification** (RFID)
<br>Either active (powered) or passive (powered by the receiver). RFID is susceptible to sniffing and replay attacks. 

* **Near Field Communication** (NFC)
<br>A high frequency subset of RFID that acts over a much shorter distance than RFID. Also susceptible to sniffing and replay (depending on use case).

* **Initialization Vector** (IV)
<br>The IV is used in wireless systems as the randomization element at the beginning of a connection. Used in WEP and usually sent in plaintext as a 24 bit key.

* **On-Path Attack/Man In The Middle** (MITM)
<br>Occurs when an attacker is able to place themself in the middle of two other hosts that are communicating. The goal is for the attacker to intercept all communication from one of the hosts so that they can view and modify the traffic. One example is session hijacking which utilizes the session cookie to impersonate the legitimate session. Also takes the form of man in the browser (MITB) to utilize browser helper objects or extensions to intercept traffic.

## Layer 2 Attacks
* **Address Resolution Protocol (ARP) Poisoning**
<br>When an attacker sends ARP messages to a host in order to influence redirection of traffic to the wrong host. The ARP message types are:
1. ARP Request - Who has this IP?
2. ARP Reply - I have this IP
3. Reverse ARP Request (RARP) - Who has this MAC?
4. Reverse ARP Reply - I have this MAC

* **MAC Flooding**
<br>An attack where the ARP table of a switch is flooded with addresses so that the switch acts more like a hub, sending out packets on all ports.

* **MAC Cloning**
<br>The act of changing a MAC address to bypass security checks based on a MAC address.

## Domain Name System (DNS)

* **Domain Hijacking**
<br>The act of changing the registration of a domain name without the permission of its original registrant.

* **DNS Poisoning**
<br>When incorrect or altered information is entered into a DNS server, providing a false response to DNS queries for that domain name.

* **Universal Resource Locator (URL) Redirection**
<br>Usually occurs when an attacker provides a URL that is slightly different than the legitimate one. The attacker will then harvest any information provided, and possibly redirect it to the legitimate site.

* **Domain Reputation**
<br>IP Addresses have reputation associated with them. If this score gets too low, cloud services may get turned off for the IP in question.

## DDoS
* **Network**
<br>When service is denied by overwhelming the target with network traffic.

* **Application**
<br>Applications or APIs that take user input are also subject to attack.

* **Operational Technology** (OT)
<br>This is the category for networks of industrial devices. These devices use computers to control physical processes. DoS attacks on these systems can be even more impactful.

## Malicious Code and Script Execution
* **PowerShell**
<br>A built-in command line tool suite that can control many functions of Windows. (PowerSploit, Invoke-Mimikatz)

* **Python**
<br>Programming and scripting language that is widely supported and can be used to develop tools and utilities for attacking and data anaylsis.

* **Bash**
<br>An interpreter in Linux that can read commands from a plaintext file to automate these functions and perform tasks on systems. 

* **Macros**
<br>Recorded sets of instructions that are presented to an application to automate their function. Usually takes the form of malicious code in a programming language that is rooted within another application (ex. Microsoft Office).

* **Visual Basic for Applications** (VBA)
<br>An older Microsoft technology that was used to automate internal processes in applications. Think, old version of macros. This is being phased out, but is still around today. 

# Ch.5 - Threat Actors, Vectors, and Intelligence Sources 
* **Advanced Persistent Threats** (APTs)
<br>APTs are differentiated by their focus on maintaining privileged persistent access to a network, even after data has been exfiltrated. 

* **Insider Threats**
<br>Often the result of an employee becoming disgruntled with their organization. Can also include custodial crews and/or contractors. A good defense for this is to require that critical actions are carried out by two or more employees. 

* **State Actors**
<br>Hackers employed by governments to compromise and obtain intelligence from other governments. Well funded, often carry out APT attacks.

* **Hacktivists**
<br>Hackers working together on behalf of the same cause. 

* **Script Kiddies**
<br>Individuals that do not have the skill and expertise to develop scripts, but do have the knowledge to download and run scripts that others have developed. 

* **Criminal Syndicates**
<br>Term for criminal activity on the internet.

* **Shadow IT**
<br>When parts of an organization perform their own IT functions separate from the centralized IT department. This can lead to unrealized risk in the form of misconfiguration or complete neglect for proper security practices. 

* **Competitors**
<br>Two companies in the same market that may have an interest in conducting cyber attacks against one another.

## Vectors
* **Direct Access**
<br>When the attacker has direct access to the system.

* **Wireless**
<br>The ease of connecting machines may make it easier for an attacker to access the network as well. They no longer have to physically enter the building.

* **E-mail**
<br>Used to deliver a payload. Also used heavily in social engineering.

* **Supply Chain**
<br>An attacker may be able to sneak their malicious code onto devices before the device has been sold and set up. Applies both to the components of a system, or the system itself (especially prevalent in vendor's products). 

* **Social Media**
<br>Gives the ability for an attacker to directly contact a victim, circumventing security checks that may be in place elsewhere.

* **Removable Media**
<br>Typically in the form of USB, attackers may load malicious files onto a USB storage device and drop it somewhere they know a victim will pick it up. 

* **Cloud**
<br>Company data within cloud services are also at risk for attack, and must be secured just as any data on company devices.

## Threat Intelligence Sources
* **Open Source Intelligence** (OSINT)
<br>Intelligence data collected and hosted by public sources. Some examples: DHS [Automated Indicator Sharing](https://www.cisa.gov/topics/cyber-threats-and-advisories/information-sharing/automated-indicator-sharing-ais), FBI [InfraGard Portal](https://www.infragard.org/), SANS [ISC](https://isc.sans.edu/), [VirusTotal](https://www.virustotal.com/gui/home/upload), Cisco's [Talos Intelligence Team](https://www.talosintelligence.com/).

* **Closed/Proprietary**
<br>There are some companies that offer their own threat intelligence databases that have been compiled from different sources.

* **Vulnerability Databases**
<br>A database that contains info on a wide array of vulnerabilities (Ex. NIST [National Vulnerability Database](https://nvd.nist.gov/)).

* **Public/Private Information Sharing Centers** (ISAC/ISAOs)
<br>Information Sharing and Analysis Centers exist for similar organizations to come together to share information around cybersecurity.

* **Dark Web**
<br>Content on the Internet that is restricted due to its use of specific obfuscation methods (the Onion Router). In comparison, the deep web are websites that may not be indexed by search engines, for example due to an authentication requirement, but IS accessible through a normal browser.

## Indicators of Compromise
The following are some indicators that a system has been compromised.
* Unusual outbound network traffic 
* Anomalies in privileged user account activity
* Geographical irregularities in network traffic
* Account login red flags
* Increases in database read volumes
* HTML response sizes
* Large number of requests for the same files
* Mismatched port-application traffic, including encrypted traffic on plaintext ports
* Suspicious registry or system file changes
* Unusual DNS requests
* Unexpected patching of systems
* Mobile device profile changes
* Bundles of data in the wrong place
* Web traffic with nonhuman behavior
* Signs of DDoS activity, even if temporary

## More Threat Intelligence Sources

* **Automated Indicator Sharing** (AIS)
<br>Created by DHS, allows for real-time sharing of cyber-threat information. Uses STIX and TAXII.

* **Structured Threat Information Expression** (STIX)
<br>A standardized structured language to represent cyber-threat information. 

* **Trusted Automated Exchange of Intelligence Information** (TAXII)
<br>The transport method for STIX information. Defines the services and message exchanges that enable the automated sharing of cyber-threat intelligence.

* **Predictive Analysis**
<br>Use of large sets of intelligence information to attempt to determine what a threat actor may do next.

* **Threat Maps**
<br>Geographical representations of attacks, shows where packets are originating from and being delivered to.

* **File/Code Repositories**
<br>GitHub is an example, source code for tools and applications can be stored here. This can help both defenders and attackers.

## Research Sources
* **Vendor Websites**
<br>The information on these websites is generally tailored to make you want to partner with them. 

* **Vulnerability Feeds**
<br>Quality differs among sources, however, comparing items between two vulnerability feeds can provide useful information.

* **Conferences**
<br>Conferences are usually not peer reviewed in the same way a journal article is. However, conferences can be a great way to share information and network.

* **Academic Journals**
<br>Due to the review process, these articles are already out of date by the time they are posted. 

* **Requests for Comments** (RFCs)
<br>Sets of standards to define how the Internet and protocols are established and managed. 

* **Local Industry Groups**
<br>Groups of people and organizations in similar positions that enables information sharing between the members.

* **Social Media**
<br>Can be a good way to communicate with people regarding certain cyber threats and issues.

* **Threat Feeds**
<br>Information varies a bit from vulnerability feeds in the sense that the information is related to relevant adversaries and the actively exploited vulnerabilities they use. 

* **Adversary Tactics, Techniques, and Procedures** (TTPs)
<br>Attackers commonly use similar methods that are effective, which are categorized into TTPs. 

# Ch.6 - Vulnerabilities
* **On Premise vs. Cloud**
<br>Vulnerabilities are present in both types of systems. The only difference is that an organization does not have as much visibility into the infrastructure of the cloud environment.

* **Zero Day**
<br>An exploit that is unknown to the vendor and has no patch to address it yet. Compensating controls can be used to address these. 

## Weak Configurations
Includes misconfigurations or a lack of certain configurations

* **Open Permissions**
<br>Open permissions occur when a user has permission to access devices that they should not have access to. 

* **Unsecure Root Accounts**
<br>When the root or administrator account of a system is not secured properly.  

* **Errors**
<br>Errors will lead to a non-normal operating state. If an error is not handled by one level of a system, it will begin to move up the chain. This can lead to massive issues if the error is not trapped and handled.

* **Weak Encryption**
<br>Use of old or depreciated algorithms, or attempting to develop your own algorithm are examples of weak encryption. 

* **Unsecured Protocols**
<br>Secured protocols such as HTTPS should be used over unsecured protocols such as HTTP. Other examples include SFTP and FTP, SSH and Telnet, etc.

* **Default Settings**
<br>These are only good if security was in mind when they were created.

* **Open Ports**
<br>Any unused ports should be closed if they are not specifically needed. 

## Third-Party Risks
Important to have an inventory of third-party software in the enterprise. Additionally, third-parties should be periodically assessed to see if they are still needed.

* **Vendor Management**
<br>Principle that enables organizations to control costs, drive service excellence and mitigate risks to gain increased value throughout the terms of the agreement. 

* **System Integration**
<br>The process of creating a more complex system through building a customized architecture or application, and making it work synchronously with the existing hardware, software, and communications.

* **Lack of Vendor Support**
<br>This issue occurs when a vendor's product reaches EOL, or if the vendor is no longer in business. 

* **Outsourced Code Development**
<br>Code should be created in a way that it is both maintainable and secure. Third-party code should be reviewed for backdoors and secure coding practices.

* **Data Storage**
<br>Includes backup and recovery functions for data across the enterprise. Correct access controls and security protections need to be applied based on the criticality of the data stored.

## Improper or Weak Patch Management
Strong patch management programs covers all systems and all software. Usually utilizes a change control process and an automated method of determining what patches are needed.

* **Firmware**
<br>A form of software that is usually store in hardware (microchips) so that it is present when the system boots up. Patches are still released for this type of software.

* **Operating System**
<br>Operating systems, in many cases, are able to patch themselves. 

* **Applications**
<br>Application patching requires close tracking of all applications within an organization. 

* **Legacy Platforms**
<br>Systems that are no longer being marketed as supported.

## Impacts
Resulting effects of a risk that have been realized.

* **Data Loss**
<br>Occurs when an organization actually loses information. Attackers may exfiltrate then delete or encrypt. 

* **Data Breaches**
<br>Occurs when data is released or exposed to unauthorized parties. Can be a legal issue, financial issue, and/or a reputation issue. 

* **Data Exfiltration**
<br>The process of exporting stolen data out of an enterprise.

* **Identity Theft**
<br>A crime where someone uses information on another party to impersonate them.

* **Financial**
<br>Cyber attacks inflict a financial toll on the victims, some examples of contributors are:
* Costs associated with investigating and fixing enterprise systems
* Lost orders/revenue due to system downtime
* Fines for regulator noncompliance on privacy laws
* Attorney fees from lawsuits
* Ransom payments made for ransomware
* Losses due to stolen intellectual property
* Share price decline and market capitalization loss

* **Reputation**
<br>A cyber attack can result in loss if customer confidence and loss of key employees.

* **Availability Loss**
<br>When resources are unavailable to authorized users. Can be survivable, but generally results in loss of revenue. 

# Ch.7 - Security Assessments
## Threat Hunting
Practice of proactively searching for undetected cyber threats that are inside a network.

* **Intelligence Fusion**
<br>Applying knowledge behind a threat's capabilities, infrastructure, motives, goals, and resources to the context of your environment. See the [Diamond Model of Intrusion Analysis](https://securityboulevard.com/2023/03/diamond-model-of-intrusion-analysis-a-quick-guide/#:~:text=The%20diamond%20model%20of%20intrusion%20analysis%20is%20a%20valuable%20tool,various%20pieces%20of%20threat%20information.).

* **Advisories and Bulletins**
<br>Information published by partners, security vendors, industry groups, the government, or other trusted source. These are all external sources, and should be verified, unlike threat feeds. 

* **Maneuver**
<br>Refers to the ability to move within a network (pivot, lateral movement). 

## Vulnerability Scans
* **False Positives**
<br>An indication or alert on a test that should not have alerted. 

* **False Negatives**
<br>When a test did not alert when it should have.

* **Log Reviews**
<br>The process of analyzing logs. Logs contain information on systems, account names, granted access and denied access attempts.

* **Credentialed vs. Non-Credentialed**
<br>In the context of a vulnerability scan, this refers to the privileges granted to the scanning application. A non-credentialed scan may reveal what a normal attacker would see, but a credentialed scan will be able to find deeper vulnerabilities that may be present on a system. Commonly used together.

* **Intrusive vs. Non-Intrusive**
<br>A non-intrusive scan is a simple scan of open ports and services. An intrusive scan may attempt to exploit potential vulnerabilities.

* **Application**
<br>In the context of a vulnerability scan, applications are tested for their behavior when under attack.

* **Web Application**
<br>Web applications are susceptible to many of the same attacks of normal applications. However, an added web element adds to the attack surface of the system. 

* **Network**
<br>In the context of a vulnerability scan, a network sweep is performed. This means that all systems on the network are scanned, mapped, and enumerated per ports and services. 

* **Common Vulnerabilities and Exposures/Common Vulnerability Scoring System** (CVE/CVSS)
<br>The CVE enumeration is a list of known vulnerabilities in software systems. Each vulnerability has an identification number, description, and reference. It is also assigned a risk score based on the CVSS. The scale is as follows: Low (0.1-3.9), Medium (4.0-6.9), High (7.0-8.9), and Critical (9.0-10.0).

* **Configuration Review**
<br>An important assessment item that should automatically take place on a regular basis. Misconfigurations lead to vulnerabilities. 

* **Syslog/Security Information Event Management** (SIEM)
<br>Syslog is a standard system logging protocol in Linux. A client will send logs and event messages to the syslog server. A SIEM is used to collect, aggregate, and apply pattern matching to the data. Can be enriched with lookups and other features. 

* **Packet Captures**
<br>The strategic placement of a device that will record all of the network traffic that passes through it for later playback.

* **Data Inputs**
<br>The systems that are sending information to the SIEM. This list will change based on what outputs/reports are needed to make good decisions.

* **User Behavior Analysis**
<br>Alerts generated due to deviation from normal activity of an operator. This can be baselined by a SIEM.

* **Sentiment Analysis**
<br>Used to track patterns in human emotions, opinions, or attitudes based on data. AI can be used to interpret text and make these determinations.

* **Security Monitoring**
<br>Process of collecting and analyzing information to detect suspicious behavior or unauthorized changes on the network and systems.

* **Log Aggregation**
<br>The process of combining logs together. This allows multiple systems/formats of logs to work together to provide a more comprehensive output.

* **Log Collectors**
<br>Pieces of software that gather data from multiple independent sources and feed it into one system like a SIEM.

## Security Orchestration, Automation, and Response (SOAR)
A system that will take SIEM data (and data from other sources) and assist in the creation of runbooks and playbooks to chart attack paths to valuable assets.

# Ch.8 - Penetration Testing
Simulation of an attack from a malicious outsider. Probes the network and systems for a way in, and is considered the mot aggressive form of security testing. The goal is to determine if an attacker would be able bypass security measures and access the internal network and systems.
* Can show relationships between a series of low risk vulnerabilities that may lead to a combined higher risk
* Can test the training of employees
* Can identify and test vulnerabilities that are difficult or impossible to detect with a normal vulnerability scan

Popular frameworks include:
* Open Source Security Testing Methodology Manual (OSSTMM)
* Open Web Application Security Project (OWASP)
* NIST SP 800-115
* Penetration Testing Methodologies and Standards framework (PTES)
* Information System Security Assessment Framework (ISSAF)

* **Known Environment** (White Box/Clear Box Testing)
<br>The tester has detailed knowledge of the application. Often used to test paths within an application.

* **Unknown Environment** (Black Box Testing)
<br>A software testing technique that consists of finding implementation bugs from an external or user perspective. Usually uses automated malformed/semi-malformed data injection.

* **Partially Known Environment** (Gray Box Testing)
<br>Testers have some knowledge of the software and network they are testing. 

* **Rules of Engagement**
<br>Activities of a penetration test are illegal if not authorized. Rules of engagement establish boundaries, time of testing activities, how to interact with company employees, whom to contact should something go awry. 

* **Lateral Movement**
<br>Process used by attacker to move from the initial system to other systems on the network that may sit closer to the desired target.

* **Privilege Escalation**
<br>Process of gaining increased privileges for a compromised account (vertical), or obtaining a privileged account by other means (horizontal).

* **Persistence**
<br>The ability to exist beyond a machine reboot or after disconnection. This is a main step in the APT methodology. 

* **Cleanup**
<br>Actions such as clearing logs, blocking remote logging, messing with system history, and sing reverse shells and ICMP tunnels to avoid detection and logging of malicious actions that may tip off a defender.

* **Bug Bounty**
<br>A program where companies pay hackers for revealing the details of vulnerabilities that they discover. Usually involves a cash reward. 

* **Pivoting**
<br>Similar to lateral movement, but specifically refers to moving to different system on the network. Aids in gathering more information as to where to move next to get closer to the target (lateral movement).

## Passive and Active Reconnaissance
* **Passive**
<br>Performed using methods to gain information about targeted computers and networks without actively engaging with the target systems.

* **Active**
<br>Attacker engages with the target system to find hopefully useful information. A good example is a port scan.

* **Drones**
<br>Unmanned aerial platforms capable of carrying cameras, mobile devices, and other items across normal boundaries such as wall, fences, and checkpoints. 

* **War Flying**
<br>Use of a drone to access and capture wireless network traffic.

* **War Driving**
<br>Driving past a company to map out access points and geographical information. **War Shipping** is a similar principle where an attacker ships a device somewhere that is actively scanning and sending the data to the attacker.

* **Footprinting**
<br>Use of network sniffing and scanning software to map out computer systems, networks, and the entities they belong to.

* **Open Source Intelligence** (OSINT)
<br>Technique of using publicly available information sources to gather information on a system or individual. 

## Exercise Types
* **Red Team**
<br>Composed of members focused on offense. They use their skills to mimic a real world threat environment and provide a test of a firm's defensive capabilities.

* **Blue Team**
<br>Composed of members focused on defense. They establish defensive measures and controls, as well as monitoring and providing incident response functions.

* **White Team**
<br>Primarily used during competitions for judging/scoring.

* **Purple Team**
<br>A team composed of both defensive and offensive members. They work together to establish and test defenses. 