# Ch.9 - Enterprise Security Architecture
## Configuration Management
Essential to secure systems using the specific configuration in the implementation intended. Guidance is provided by manufacturers, the government, and third parties such as the Center for Internet Security (CIS).

* **Diagrams**
<br>Commonly used in architectural specifications to communicate how the enterprise is configured. This includes both network diagrams detailing the physical and logical connections in a network, and annotated diagrams that provide essential settings. 

* **Baseline Configuration**
<br>A representation of how the system is supposed to be configured. Baselines should constantly be tested and updated based on the needs of the organization. A baseline deviation is a change from the original baseline. While not necessarily bad, these should be documented and known.

* **Standard Naming Conventions**
<br>Files, devices, and objects should use standard naming schemes so that communication and identification is easier.

* **Internet Protocol Schema**
<br>Networks should be created using subnetting and CIDR addressing so that less space is wasted and granular security controls can be applied. 

## Data Sovereignty
A new type of legislation that mandates that data stored (and in some cases originating) within their borders is subject to their laws.

## Data Protection
The policies, procedures, tools, and architectures used to ensure proper control over the data in an enterprise. 

* **Data Loss Prevention** (DLP)
<br>Solutions that are designed to protect data in transit, at rest, or in processing from unauthorized use or exfiltration.

* **Masking**
<br>Data masking involves hiding data by substituting altered values. Commonly seen as using * or x to redact elements of data.

* **Encryption**
<br>Use of sophisticated mathematical techniques to prevent persons with unauthorized access to data from actually reading the data.

* **At Rest**
<br>Data at rest refers to data that is being stored. 

* **In Transit/Motion**
<br>Data in transit is data that is being moved between systems, which is essential for organizations to realize the value of their data. 

* **In Processing**
<br>Data in processing refers to data that is actively being used by a computational element. Encryption is not a feasible mechanism for protecting data that is being used, so other methods are used such as protected memory schemes and address space layout randomization, etc.

* **Tokenization**
<br>Use of a random value to take the place of a data element that has traceable meaning. Preserves relational integrity while providing no real meaning for other use.

* **Rights Management**
<br>The systematic establishment of rules and order to the various rights that users can invoke over digital objects. At the file level, common rights include read, wright, and execute. At the context level, there are rights such as editing, printing, copying, replaying, and so on. This is sometimes referred to as **Digital Rights Management** (DRM). 

## Other Enterprise Security Considerations
* **Geographical Considerations**
<br>Compliance can become a tricky issue when other countries are involved. Making sure data related to citizens of other countries or stored on servers in other countries abides by their regulations is very important. 

* **Response and Recovery Controls**
<br>Related to disaster recovery (DR) and business continuity (BC). While data protection measures and backups need to be configured, they also need to be tested. 

* **Secure Sockets Layer/Transport Layer Security** (SSL/TLS)
<br>Designed to secure the integrity and confidentiality of data. SSL/TLS Inspection requires a point where the data can be decrypted and inspected. This requires that the appliance has access to the keys used to encrypt/decrypt the data. Next-generation firewalls (NGFWs) have this functionality built in. As it relates to SSL/TLS inspection, there are two types: server protection and client protection. Server protection inspects incoming connections to servers. Client protection inspects outgoing connections from clients on the network.  

* **Hashing**
<br>A technology where the uniqueness of a data element can be represented in a fixed-length string. 

* **API Considerations**
<br>Authentication and authorization should be used to secure the connections between different applications. 
## Site Resiliency
The idea of restoration sites that are available in case of a disaster at the primary site. 

* **Hot Sites**
<br>A fully configured environment that can be operational immediately or within a few hours. Generally has current backups of data. 

* **Warm Sites**
<br>A partially configured environment designed to be operational within a few days. The site may contain the peripherals and software, but not expensive components. May have old backups.

* **Cold Sites**
<br>An environment with only the basic environmental controls necessary to operate. May take weeks for it to become operational. Does not contain any current or backup data. 

## Deception and Disruption
Tools defenders use to deceive adversaries into revealing themselves. Because normal users should never access these systems, any activity may immediately reveal a threat.

* **Honeypots**
<br>A server designed to act like a real server on a corporate network, but it contains fake data. Acts like a trap for attackers. 

* **Honeyfiles**
<br>A file designed to look like a real file, but the data is fake. May trigger an alert in the DLP solution.

* **Honeynet**
<br>A network designed to loo like a corporate network, a collection of honeypots. 

* **Fake Telemetry**
<br>synthetic network traffic that resembles genuine communications to make honeypots and honeynets look legitimate. 

* **DNS Sinkhole**
<br>A DNS provider that returns specific DNS requests with false results. As a result, the requestor is directed to the wrong website, usually a non-routable address. Used to direct malicious traffic away from a network, while capturing the traffic for analysis.

# Ch.10 - Virtualization and Cloud Security
## Cloud Models
Generally, cloud computing makes the hardware setup process easier, although, this comes with less control over the systems.

* **Infrastructure as a Service** (IaaS)
<br>Cloud based systems delivered as a virtual computing solutions. Gives administrators the most control over the hardware.

* **Platform as a Service** (PaaS)
<br>Computing platforms in the cloud. For example, multiple sets of software working to provide services such as database services. Abstracts the underlying infrastructure by providing a platform, for example, an application development environment. 

* **Software as a Service** (SaaS)
<br>Software that is provided to end users from the cloud. This software does not need to be installed on client machines, and can instead be used via the Web.

* **Anything as a Service** (XaaS)
<br>Specific services that are offered via the cloud. An example could be Disaster Recovery as a Serivce.

* **Level of Control in Hosting Models**
<br>See figure 10-1 on page 161 of the book.

* **Public Cloud**
<br>A cloud service rendered over a system open for public use. Users are separated by security restrictions. Example is Google Drive.

* **Community Cloud**
<br>A cloud service where several organizations with a common interest share a cloud environment. 

* **Private Cloud**
<br>Reserved resources only used by one organization. More expensive, but comes with less exposure and more control over security, processing of information, and handling of data.

* **Hybrid Cloud**
<br>When multiple types of cloud environments are used together. They are not necessarily joined together. Sensitive data may be stored in a private cloud, whereas information regarding a vulnerability, for example, is stored in the community cloud. 

## Other Components of Cloud Computing
* **Cloud Service Providers**
<br>Firms large and small, including Google, Amazon, Linode, and others. Contacts with these companies are very important, as if something is not in the contract it will not be done. 

* **Managed Service Provider/Managed Security Service Provider** (MSP/MSSP)
<br>An MSP is a company that remotely manages a customer's IT infrastructure. A MSSP remotely manages a customer's security services. Contracts are also important here, as scope is defined in the contract. 

* **On-Premises vs. Off-Premises**
<br>On-premise systems are under full control of the organization. Off-premise systems are hosted somewhere else, but local resources are not used and scaling can be much easier. 

* **Fog Computing**
<br>Use of someone else's computers for processing a workload. Uses intelligent gateways to determine the most efficient split of processing between the local system and cloud systems.

* **Edge Computing**
<br>Computing/processing performed at the edge of a network. This means that devices (commonly web applications and IoT devices) are closer to the processing devices.

* **Thin Client**
<br>A lightweight computer with limited resources. It primarily communicates with another machine, such as a server, to complete most of the processing work. 

* **Containers**
<br>Mechanism where an OS may be shared and computing resources are separated. Allows for multiple instances of an application with very low overhead. Docker is a great example of this. Standardized by the Open Container Initiative (OCI). 

* **Microservices/Application Programming Interface** (API)
<br>An API is a way to specify how one interacts with a piece of software. For example, a web server using REST API has GET, POST, PUT, and DELETE methods. Microservices is a different architectural style in that a system is divided into a series of small modules that can be coupled together to produce a complete system, which allows for more rapid development and maintenance of code. 

## Infrastructure as Code (IaC)
Use of machine-readable definition files to manage and provision computer systems.

* **Software Defined Networking** (SDN)
<br>Allows for control over network hardware using software/programs. Separates the control and data aspects into separate layers.

* **Network Function Virtualization** (NFV)
<br>Allows for the virtualization of networking devices.

* **Software-Defined Visibility** (SDV)
<br>While a traditional firewall needs to be placed in line with the data flow, SDV allows the device to be placed elsewhere. Software is used to route traffic to the device as if it were physically placed in line. 

## More Cloud Concepts

* **Serverless Architecture**
<br>A way to develop and run applications and services without owning and managing an infrastructure by using a cloud service provider.

* **Services Integration**
<br>Connection of infrastructure and software elements to provide specific services to a business entity. Instead of an organization developing their own integration, a provider may be able to offer the integration for a low cost. 

* **Resource Policies**
<br>Management of processing power, applications, security requirements, access control, etc. 

* **Transit Gateway**
<br>A network connection used to interconnect virtual private clouds (VPCs). Controls the communication between the organization's infrastructure and the cloud provider's network.

## Virtualization
Allows a computer to have more than one OS present and operating at the same time. Utilizes a hypervisor, which controls I/O and memory management. 

* **Type I**
<br>Runs directly on system hardware. ESXi is an example. Allows for many many VMs.

* **Type II**
<br>Runs on top of a host operating system. VMWare Workstation is an example. Allows for a few VMs.

* **Virtual Machine Sprawl Avoidance**
<br>Sprawl is the uncontrolled spreading and disorganization caused by lack of structure when many similar elements require management. Requires naming conventions and proper storage architectures to make finding a VM quick and efficient. 

* **VM Escape Protection**
<br>VM escape is where malware or an attacker escapes from the VM to the underlying OS. 

# Ch.11 - Secure Application Development, Deployment, and Automation Concepts
## Environment
Separate computing areas designed to provide isolation between the functions of development, test, staging, and production.

* **Development**
<br>Sized, configured, and set up for developing applications and systems. Hardware does usually not need to be scalable. 

* **Test**
<br>Closely mimics the production environment so that systems and applications can be fully tested prior to deployment in production. 

* **Staging**
<br>An optional environment. Usually employed when an organization has multiple production environments. 

* **Production**
<br>Where the systems work with real data. By design, very few changes occur in production. Those that do need to pass through the change management process.

* **Quality Assurance** (QA)
<br>Common step in software manufacturing. Should come from the building phase, not inspection phase after the fact. 

## Secure Application Development Concepts
* **Provisioning and Deprovisioning**
<br>Process of assigning and removing permissions from objects. For example, an application threat should only have elevated privileges while those privileges are required for operations. Once complete, the access should be revoked.

* **Integrity Management**
<br>Utilizing good codebase practice through version control via a directory of hash values that denote different versions of the codebase.

## Secure Coding Techniques
The secure development lifecycle (SDL) involves processes like input validation, error and exception handling, and XSS/XSRF mitigations. Also involves other general processes like security testing, fuzzing, and patch management.

* **Normalization**
<br>The process of converting user input to a consistent (canonical) form that can be processed. An example is converting a URL encoded string into its actual representations before processing. 

* **Stored Procedures**
<br>Precompiled methods of interfacing with database engines. Efficient, but not as flexible as parameterized queries or building SQL statements. Used in SQL, Java, C, etc.

* **Obfuscation/Camouflage**
<br>Does not work well in code, as eventually someone will need to read and modify the code. However, this works well for publicly exposed elements, such as server names. 

* **Code Reuse and Dead Code**
<br>Code reuse can save costs, but risk analysis should take place before making a decision. Dead code is code in a program that obtains results that are never used in the program. 

* **Server-Side vs. Client-Side Execution and Validation**
<br>Input validation on the client side is more efficient for a server, however, these requests can be modified in transit. This means that any critical value checks should always take place on the server side. 

* **Memory Management/Memory Leak/Garbage Collection**
<br>Memory management are the actions used to control assignment of memory to variables, and reclaiming it when no longer in use. A memory leak occurs when memory is mismanaged, resulting in a growing amount of memory being used. The garbage collector is the term for routinely reclaiming memory that is not needed by a program. Most newer programming languages automatically employ a garbage collector. 

* **Use of Third-Party Libraries and Software Development Kits** (SDKs)
<br>SDKs are packaged sets of software programs and tools for creating applications on vendor platforms. It is not valuable to code certain functions that have already been coded and debugged.

* **Data Exposure**
<br>The loss of control over data from an operational system. 

* **Open Web Application Security Project** ([OWASP](https://owasp.org/))
<br>A nonprofit foundation for improvement of web-based application software security. Contains useful guidelines for webapp development. Best known for the top ten list of software vulnerabilities.

## Software Diversity
Use of common methods in software will increase the likelihood that a common vulnerability will be shared. Having different components/software elements is known as software diversity.

* **Compilers**
<br>Compilers take computer programs written in a coding language and converts it to a set of codes that can run on system hardware. Compilers can manage memory, code efficiency, etc.

* **Binaries and Binary Diversity**
<br>Generally, the same set of instructions will be processed identically on two systems. To make attacker harder, randomization is needed in memory. Binary diversity is the creation of identically functioning binary images, but with slight variations in instances. This includes different locations in memory variables, different pointer offsets, and different layouts in computer memory. (See [MVEE](https://www.google.com/search?q=Multivariant+Execution+Environment+explained&rlz=1C1CHBF_enUS1003US1003&sxsrf=APwXEdeph-J1AHVXzGH-4h0Na2alK0ILFA%3A1687433613740&ei=jTGUZJXkLJykptQPr7KyoAw&ved=0ahUKEwjV3oOJ5Nb_AhUckokEHS-ZDMQQ4dUDCBA&uact=5&oq=Multivariant+Execution+Environment+explained&gs_lcp=Cgxnd3Mtd2l6LXNlcnAQAzIHCCEQoAEQCjoHCCMQigUQJzoHCAAQigUQQzoHCC4QigUQQzoICAAQigUQkQI6CwgAEIoFELEDEIMBOgsIABCABBCxAxCDAToKCAAQigUQsQMQQzoLCC4QrwEQxwEQgAQ6BQgAEIAEOgUILhCABDoHCAAQgAQQCjoTCC4QgwEQxwEQsQMQ0QMQgAQQCjoKCC4QgAQQsQMQCjoKCAAQgAQQsQMQCjoTCC4QgAQQsQMQgwEQxwEQ0QMQCjoNCC4QgAQQxwEQrwEQCjoTCAAQDRCABBCxAxCDARCxAxCDAToHCAAQDRCABDoTCC4QDRCABBCxAxCDARCxAxCDAToLCC4QigUQsQMQgwE6DQguEA0QgAQQsQMQsQM6CgguEA0QgAQQsQM6BQghEKABOgcILhANEIAEOhUILhANEIAEEJcFENwEEN4EEOAEGAE6BQghEKsCOgcIIxDqAhAnOhUIABADEI8BEOoCELQCEIwDEOUCGAI6FQguEAMQjwEQ6gIQtAIQjAMQ5QIYAjoICAAQgAQQsQM6CAguEIAEELEDOhEILhCABBCxAxCDARDHARDRAzoLCAAQgAQQsQMQyQM6CAgAEIoFEJIDOggIABCABBDJAzoICC4QsQMQgAQ6FgguELEDEIAEEJcFENwEEN4EEOAEGAE6DQgAEIAEELEDEIMBEAo6EAgAEA0QgAQQsQMQgwEQsQM6DQgAEA0QgAQQsQMQsQM6CggAEA0QgAQQsQM6DQgAEA0QgAQQsQMQgwE6CAgAEBYQHhAKOggIABAFEB4QDToICAAQCBAeEA06CggAEAgQHhANEA86CggAEB4QDRAPEAo6CAgAEIoFEIYDSgQIQRgAUABYjoQBYPaEAWgOcAB4AIABngGIAcglkgEENTEuNZgBAKABAbABFMABAdoBBggBEAEYFNoBBggCEAEYCw&sclient=gws-wiz-serp))

## Automation/Scripting
Also known as DevOps, or SecDevOps. Allows for continuous integration, delivery, and monitoring by enabling communication between product management, software development, and operations groups.  

* **Automated Courses of Action**
<br>Automation allows for more efficient distribution of work. Can remove manual labor costs while allowing personnel to focus on more valuable analysis work.

* **Continuous Monitoring**
<br>The technologies and processes employed to enable rapid detection of compliance issues and security risks. May feed alerts to personnel for review and action. 

* **Continuous Integration**
<br>Continually updating and improving the production codebase. Reducing code pushes from a few large updates to more smaller updates. This makes testing much easier as well. 

* **Continuous Delivery**
<br>Enables delivery of updates when they are ready rather than on a fixed release schedule. Operators still control the push to production.  

* **Continuous Deployment**
<br>Automatically applying updates to production environments. 

## Other Automation Concepts
* **Elasticity**
<br>Characteristic that something is capable of change without breaking. Software should be able to run in many different environments without sacrificing security.

* **Scalability**
<br>Ability for software to process higher workloads on its current resources (scale up) or on additional resources (scale out). Brings up issues of synchronization, as a system is only as fast as its slowest link.

* **Version Control**
<br>Tracking of what version of a program is being worked on and/or used. 

# Ch.12 - Authentication and Authorization
## Authentication Methods
Authentication is the process of verifying an identity previously established in a computer system. 

* **Directory Services**
<br>A directory is a data storage mechanism that is stored in a tree-like structure. The most popular implementation of this is LDAP and LDAPS.

* **Federation**
<br>Defines policies, protocols, and practices to manage identities across systems and organizations. Utilizes Security Assertion Markup Language (SAML) to allow users to access resources across multiple enterprises with a single credential. 

* **Attestation**
<br>Requirement to provide some evidence to verify that the entry is correct or valid. For example, a service will check if credentials are valid so it can attest that the user is legitimate. 

* **Smart Card Authentication**
<br>A normal sized card that has ICs that are able to carry long cryptographic tokens. Used to combine "something you know" with "something you have."

### Technologies
* **Time-Based One-Time Password** (TOTP)
<br>Use of a secret key with a specific timestamp to generate a one-time password (OTP).

* **HMAC-Based One-Time Password** (HOTP)
<br>An algorithm used to authenticate a user through an authentication server. HMAC stands for hash-based messaged authentication code.

* **Short Message Service** (SMS)
<br>Some systems will send a code to a user via SMS to verify that a credential was entered by the expected person.

* **Token Key**
<br>A physical device that carries a digital token. Considered "something you have."

* **Static Codes**
<br>Codes that do not change. If compromised, these codes are no longer useful. Usually encrypted during transmission for this reason.

* **Authentication Applications**
<br>Usually a mobile device application that generates a code. Verifies that the user is in possession of the mobile device. 

* **Push Notifications**
<br>A user will receive an alert or notification on their phone with options to approve or deny the authentication attempt. 

* **Phone Call**
<br>When a system calls the number to deliver the token code. 

## Biometrics
Measurements of biological factors, then converting it to a numerical value or template. Once enrolled, it can be used to authenticate a person.

* **Fingerprint**
<br>Measurement of the unique pattern of a person's fingerprint.

* **Retina**
<br>Measurement of the blood vessel patterns in the back of the eye. 

* **Iris**
<br>Measurement of the pigmentation of the iris.

* **Facial**
<br>Measurement of the facial structure of a person.

* **Voice**
<br>Measurement of the unique tonal qualities and speech patterns of a person's voice.

* **Vein**
<br>Measurement of blood vein patterns, usually in the palms, fingers, or retina. 

* **Gait Analysis**
<br>Measurement of the pattern expressed by a person as they walk. 

* **Efficacy Rates**
<br>As it relates to biometric authentication, the rate at which biometrics fail to correctly accept or deny authentication.

* **False Acceptance** (FAR)
<br>When authentication is accepted when it should have been denied.

* **False Rejection** (FRR)
<br>When authentication is denied when it should have been accepted.

* **Crossover Error Rate** (CER)
<br>The point at which the FAR and FRR is equal. 

## Multifactor Authentication (MFA) Factors and Attributes
The combination of two or more types of authentication. The goal is to make it more difficult for attackers to obtain all the correct materials for authentication.

### Factors
* **Something You Know**
<br>A piece of information that (hopefully) only you know. Examples of this includes passwords or answers to security questions.

* **Something You Have**
<br>An item that can be possessed physically. Can become lost or stolen. This includes physical devices like an app on a mobile device, or a Yubikey.

* **Something You Are**
<br>Refers to biometrics. A drawback with these is that they cannot be changed much or easily. 

### Attributes
Focuses on elements associated with the user.

* **Somewhere You Are**
<br>Use of GPS data as a factor in the authentication process.

* **Something You Can Do**
<br>A physical action that you perform uniquely, such as a signature or gait analysis.

* **Something You Exhibit**
<br>Could be a brainwave response to seeing a picture, or the results of a lie detector test. 

* **Someone You Know**
<br>Relates to the principle of having someone vouch for you. Electronically done though a chain of trust, where people digitally sign each other's keys.

## Authentication, Authorization, and Accounting (AAA)
* **Authentication**
<br>Process of verifying an identity previously established in a computer system.

* **Authorization**
<br>Process of permitting or denying access to a specific resource. 

* **Accounting**
<br>Process of ascribing resource usage by account for the use of tracking utilization.

# Ch.13 - Cybersecurity Resilience
## Redundancy
Use of multiple independent elements to perform a critical function in case one element fails. 

* **Geographic Dispersal**
<br>Keep offsite backups of data so that if one site is hit with a physical disaster, the backups will be protected.

### Disk
Protection measures for data storage.

* **Redundant Array of Inexpensive Disks Levels** (RAID)
<br>RAID 0 - Striping - Increases access time by spreading data among multiple disks. Requires at least 2 drives.
<br>RAID 1 - Mirroring - Protects data by making a copy of one disk on a second disk.
<br>RAID 2 - Bit-Level ECC - Not used, but uses striping at the bit level (as opposed to the block level) so that data can be recovered if a disk is lost. Requires at least 3 disks.
<br>RAID 3 - Byte-Striped with Error Check - Uses striping at the byte level so that data can be recovered if a disk is lost.
<br>RAID 4 - Dedicated Parity Drive - Stripes data across several disks, and uses a drive for parity-based error checking.
<br>RAID 5 - Block-Striped with Error Check - Commonly used, stripes data at the block level and spread parity data across the drives. Provides speed and reliability.  
<br>RAID 6 - Duplication of parity data across disks. Can sustain 2 drive failures. Requires at least 4 drives.
<br>RAID 10 - A stripe of mirrored drives. 

* **Multipath**
<br>When multiple connections are places between a storage device an a system. Provides redundancy in the event that one connection stops working.

### Network
Networks can be major points of failures, and should be architected accordingly. 

* **Load Balancers**
<br>Moves loads across a set of resources in an effort not to overload individual servers. Best for stateless systems.

* **Network Interface Card Teaming** (NIC)
<br>A technology employed that combines multiple NICs into one virtual NIC. Allows a server to benefit from load balancing, fault tolerance, and failover.

### Power
* **Uninterruptible Power Supply** (UPS)
<br>Power supply systems that have a temporary battery backup in the event of a power failure. Usually allows for 20 minutes of runtime.

* **Generator**
<br>Backup generators are used to provide power when normal sources of electricity is lost. Usually powered by gas or diesel. Powers only necessary equipment.

* **Dual Supply**
<br>A system where two PSUs are used. In the case that one power supply is lost, the other continues to carry the load. Usually hot-swappable.

* **Managed Power Distribution Units** (PDUs)
<br>A device designed to handle the electrical power for server racks. Efficiently converts AC to DC and manages the heat produced, while also protecting the system from surges. 

## Replication
Having another copy of something in case the original is lost or damaged.

* **Storage Area Network** (SAN)
<br>A dedicated network that connects computers to storage elements. May have a higher data rate than the rest of the network. 

* **Virtual Machine**
<br>VM technologies can enable replication of processing units that can be manipulated between different computers. 

## Backup Types
* **Full**
<br>All files and software are copied onto the storage media. Restoration involves copying all the files back to the system. Can take a lot of time.

* **Differential**
<br>Copies only the files that have changed since the last full backup. Requires a full backup. To restore, you need the last full backup and the last differential backup. 

* **Incremental**
<br>Copies only files that have changed since the last full or incremental backup. To restore, you need the last full backup and every incremental backup since the last full backup.

* **Snapshot**
<br>A copy of a VM at a specific point in time. Copies the files that store the VM. Very easy to revert to a snapshot. 

### Other Backup Concepts
* **Tape**
<br>A storage medium that stores data in one long tape, requiring the tape to physically move the tape to the data location.

* **Disk**
<br>A hard disk or solid state drive.

* **Copy**
<br>Simplest form of backing up data, but quickly breaks down as the data scales up. Useful in a pinch.

* **Network Attached Storage** (NAS)
<br>Use of a network connection to attach a single external storage device to a machine. 

* **Storage Area Network** (SAN)
<br>A network of multiple storage devices, much better suited for backups.

* **Cloud**
<br>Can be a convenient way to store backups over the web, but the vendor has control over the data.

* **Image**
<br>A specific backup file that captures the entire disk structure. 

* **Online vs. Offline**
<br>Online backups are those that are accessible via the Internet. Offline backups are those that are stored on an offline system or media.

* **High Availability**
<br>Refers to the ability to maintain the availability of data and operational processing despite a disruption.

* **Fault Tolerance**
<br>Refers to achieving high availability in the event of a technical fault.

* **Restoration Order**
<br>The idea that certain parts of a system should be restored first. For example, if it will take a day to restore the entire database, other faster functions should be restored first.

## Nonpersistence
Refers to system items that are not permanent and can change. An example would be the state of a VM, or the Windows Registry.

* **Revert to Known State**
<br>The process of restoring to a point where the system was known to be functioning properly.

* **Last Known-Good Configuration**
<br>An option in Windows that allows you to revert to a known state.

* **Live Boot Media**
<br>Booting to a flash drive that contains an image of the OS.

## Diversity
Having identical systems across the environment means that one fault will likely effect all similar devices. 

* **Technologies**
<br>Utilizing many different overlapping technologies (defense-in-depth) greatly improves chances of detecting a threat.

* **Vendors**
<br>Using different vendors with different approaches can make it more difficult for an adversary to beat security controls.

* **Crypto**
<br>Multiple secure cryptographic solutions should be configured and agreed upon by both servers and clients in an environment.

# Ch.14 - Embedded and Specialized Systems
## Embedded Systems
Computers that are an integral part of a larger system. Can be as simple as a microcontroller with a way to interface with it, or a combination of many microcontrollers. Generally are created to serve a single function. 

* **Raspberry Pi**
<br>A low-cost, single board computer that is capable of computing workloads and connecting to internet. The environment it is deployed into is the major risk factor.

* **Field Programmable Gate Arrays** (FPGA)
<br>Electronic circuits programmed to perform a specific function. Utilizes a matrix for configurable logic blocks (CLBs) to manage the logic of the circuit. More flexible, but not as fast as application-specific integrated circuits (ASICs), which are custom manufactured for specific design tasks.

* **Arduino**
<br>A controller designed to provide computer control to hardware projects without the overhead of a full computer, OS, etc. Interfaces with sensors and devices.

## Supervisory Control and Data Acquisition/Industrial Control System (SCADA/ICS)
Systems designed to control automated systems in cyber-physical environments. Usually includes a way for an operator to control the system called a human-machine interface (HMI). [Stuxnet](https://www.trellix.com/en-us/security-awareness/ransomware/what-is-stuxnet.html) was an attack against Iranian nuclear facilities.

* **Facilities**
<br>SCADA systems in facilities can be found controlling HVAC, water pumps, escalators/elevators, fire alarms, etc.

* **Industrial**
<br>In the context of SCADA systems, these would be found in environmental monitoring, security, fire alarms, etc.

* **Manufacturing**
<br>SCADA systems will generally control manufacturing equipment and machinery. Should be placed on a very strict network segment.

* **Energy**
<br>Electrical, chemical, petroleum, pipelines, nuclear, solar, hydrothermal, etc. 

* **Logistics**
<br>Transportation of materials. Sea, roads, rail, and air transport. 

## Internet of Things (IoT)
Term used for a wide range of devices that connect directly to the Internet to create a distributed sensor processing system for a specific function.

* **Sensors**
<br>Devices that measure something physical and return data that can be used by a system.

* **Smart Devices**
<br>Devices that use a microcontroller and an internet connection to perform extended functions.

* **Wearables**
<br>Devices that are meant to be worn on the body, such as watches, that tend to measure biometric signals such as heart rate and body movements.

* **Facility Automation**
<br>Sensors and controllers that use an "If This Then That" (IFTT) logic. For example, if the temperature rises above 70 degrees, power up the air conditioner.

* **Weak Defaults**
<br>A condition where default settings are generally known, leaving the system vulnerable to an attacker. 

## Specialized Systems
Systems designed for special purposes. For all of these systems, upgrading operating systems can be very difficult. They generally should not be placed on a network. If they need to be, they should be completely separate from all other computers. 

* **Medical Systems**
<br>Ranges from small implantable devices to large imaging machines. These devices can both measure vital signs, and control vital functions. These devices have a direct impact on a person's health. 

* **Vehicle Systems**
<br>Cars utilize a controller area network (CAN) to allow all microcontrollers to communicate with each other. However, it has been found that internet enabled cars are able to be completely controlled through the internet. 

* **Aircraft Systems**
<br>Aircraft also have many computer systems in them that need to be protected. 

* **Smart Meters**
<br>Also known as advanced metering infrastructure. Refers to meters in utilities, such as electric meters. 

## Other Embedded Systems
* **Voice over IP** (VoIP)
<br>Transmission of voice communications over IP networks. Use of IP opens new risks like spoofing, which requires more authentication to thwart.

* **Heating, Ventilation, Air Conditioning** (HVAC)
<br>Connectivity between microcontrollers allows for efficient operations and reduced cost. However, these increase the attack surface for attackers, which can have major consequences. 

* **Drones**
<br>Also known as unmanned aerial vehicles (UAV). Higher end drones have internet connectivity, which enables remote control of the device.

* **Multifunction Printers** (MFPs)
<br>Combination of a printer, scanner, and fax machine. Utilized embedded processors to host a print server, manage printing, and allow network connectivity. [PrintNightmare](https://www.papercut.com/blog/print_basics/windows-print-nightmare-explained/)

* **Real-Time Operating Systems** (RTOSs)
<br>Designed for devices where the processing must occur in real time and data cannot be queued or buffered for any amount of time. Anti-lock brakes would need this type of embedded system.

* **Surveillance Systems**
<br>Includes IP cameras that utilize sensors, network stacks, and other computing features to provide a video stream. In some cases, these devices have a built-in VPN to protect the video stream.

* **System on a Chip** (SoC)
<br>A complete computer system miniaturized on a single IC. Designed to provide the full functionality of a computing platform on a single chip. May have memory separate. Common in mobile devices and tablets. 

## Communication Considerations
Relates to the networking needs for a system. Dependent on the range needed, data transfer needs, and with whom the communication will be with.

* **5G**
<br>Latest generation of mobile radio-based network. High bandwidth and low latency. Can get up to 20 Gbps download speeds.

* **Narrow-Band Radio**
<br>Significantly longer ranges while providing less bandwidth. Uses narrow-band frequencies.

* **Baseband Radio**
<br>Original bandwidth produced by a signal, typically 20-20,000 Hz. Requires encoding or modulation. In comparison, broadband radio bundles multiple signals together, and requires equipment on the receiving end to separate the signals.

* **Subscriber Identity Module Cards** (SIM)
<br>A device used to hold key information needed to conduct communications across telecommunication networks. Identifies users with other key information for billing purposes.

* **Zigbee**
<br>A low-power mesh radio service used to connect sensors and basic devices.

## Constraints
* **Power**
<br>Power must come from a source such as the power grid, a battery, solar, etc. When power is lost, the device stops functioning. 

* **Compute**
<br>Directly intertwined with power consumption. Excess computing will waste power that may be needed. FPGAs and ASICs attempt to address this. 

* **Network**
<br>Network connectivity requires use of a receiver, which takes from computation capabilities and power. However, it is generally necessary for embedded systems such as IoT devices.

* **Cryptographic Functions**
<br>As it relates to embedded systems, lightweight cryptographic algorithms need to be used to preserve computing and power, while still providing confidentiality.

* **Inability to Patch**
<br>Rooted in design decisions, usually in single-purpose devices. Raspberry Pis and Arduinos tend to get updates, but single purpose IoT devices may not.

* **Authentication**
<br>Because embedded devices don't always work in the computer ecosystem, authentication can be overlooked. Weak default accounts on these devices can leave them open for attack. (Weak Defaults)

* **Cost**
<br>The functionality of a device must justify its cost. Keeping cost down is also a reason why security may be overlooked.

* **Implied Trust**
<br>Trust that has not been specifically set up, but still exists. A given in many specialized systems because they are not designed to operate in the general-purpose computing environment. Easier connectivity, easier attacking.

# Ch.15 - Physical Security Controls
* **Bollards/Barricades**
<br>Walls, fences, gates, and doors. Bollards are specifically concrete posts that prevent a vehicle from entering a specific area. 

* **Access Control Vestibules**
<br>Also known as a mantrap. Combats tailgating by only allowing one person through an entry point at a time. The second door remains locked until the first door is closed and locked.

* **Badges**
<br>Radio frequency identification (RFID) cards are a common implementation of badges. Allows a card to be swiped near a reader to unlock a door.

* **Alarms**
<br>Serves to alert operators to abnormal conditions. Sensors must be in place to detect these conditions and send a signal to the alarm. 

* **Signage**
<br>Informational devices that can be used to provide information about precautions in a certain area. Also informs people if an area is restricted. 

* **Industrial Camouflage**
<br>The act of rendering an item not readily observable. Principle of hiding in plain sight. 

* **Closed-Circuit Television** (CCTV)
<br>Video surveillance systems that come in both networked and non-networked packages. IP-based CCTV systems are vulnerable to standard network attacks, such as DoS. 

## Cameras
Enables the re-creation of scenes at a later date. Especially useful as evidence in court. 

* **Motion Recognition**
<br>Technology that enables cameras to detect the presence of a person using infrared (IR) radiation. Cuts down on search time and recording space.

* **Object Detection**
<br>Technology that enables a camera to identify the object it is recording. 

## Personnel
People on the ground is an important part of physical security. Includes guards, lobby workers, and others. 

* **Guards**
<br>Employees hired to specifically monitor entrances and exits. Can maintain access logs of who is entering and leaving. 

* **Robot Sentries**
<br>Robots that patrol empty buildings and can detect the presence of unauthorized people. Can do basic guard work.

* **Reception**
<br>Used as buffer zoned between different areas of a building. Acts as a visitor check in area for each section.

* **Two Person Integrity/Control**
<br>Having two people to perform a critical task or function allows for checks and balances. If one fails the other may be able to correct the error.

## Locks
Securing of a device or system so that only an authorized individual can access it.

* **Biometrics**
<br>Measurement of biological attributes to identify a party. In the context of physical security, can be used for accessing a building or, more commonly, mobile devices.

* **Electronic**
<br>Devices that impede a specific function unless a code is entered. Not susceptible to physical bypass, but can have vulnerabilities in the algorithm that updates the secret "combination."

* **Physical**
<br>Physical locks can be placed on objects so that only the person with the correct key can open it. Susceptible to physical manipulation. 

* **Cable Locks**
<br>Think bike locks. Can also be used to secure computers. 

## Other Physical Security Concepts
* **USB Data Blocker**
<br>A device that blocks the data pins on a USB port so that someone with physical access to the computer can not transfer any data to it.

* **Lighting**
<br>Proper lighting is necessary for physical security. Intruders will lurk in dimly lit areas as there is a lesser chance of being observed.

* **Fencing**
<br>A physical barrier around a property. Can also be used indoors, commonly referred to as a cage.

## Fire Suppression
Systems designed to provide protection against the damage from a fire that spreads in a facility. They do not prevent the fire from occurring, but they attempt to stop them.

* **Water-Based Fire Suppression Systems**
<br>Sprinklers on the ceiling is a good example. Does not mix well with electronics.

* **Clean-Agent Fire Suppression Systems**
<br>Use of CO2, argon, or Inergen systems to put out a fire. These methods attempt to cut off oxygen from the fire. 

* **Handheld Fire Extinguishers**
<br>Class A: Common combustibles
<br>Class B: Combustible liquids
<br>Class C: Electrical
<br>Class D: Flammable metals

* **Fire Detection Devices**
<br>Fire detectors are able to alert people to a fire before it spreads much. Two types are ionization (smoke disrupts transfer of ions/electricity) and photoelectric (smoke blocks light from a sensor). Another two types are heat activated and flame (infrared) activated. 

## Sensors
Enables the detection of specific physical elements.

* **Motion Detection**
<br>In an area where traffic is not expected, these devices can detect and alert to movement. Most are based on infrared radiation and can detect changes of a warm body moving.

* **Noise Detection**
<br>A sensor that listens for sounds. Ordinary things have specific spectral signatures that the sensor can be tuned to. For example, glass breaking has its own sound signature. 

* **Proximity Reader**
<br>Sensors that provide a signal at a specified distance.

* **Moisture Detection**
<br>A remote means of monitoring moisture levels from water leaks to humidity problems. 

* **Cards**
<br>Sensing cards can allow for automatic logging of entry and exit.

* **Temperature**
<br>Sensors that read the temperature of an area. Useful in server rooms.

## More Physical Security Concepts
* **Drones**
<br>Can be used for monitoring/inspection. An example is an electric company that uses drones to inspect power lines. 

* **Visitor Logs**
<br>A record of who accessed a facility at what time. 

* **Faraday Cages**
<br>An enclosure of conductive material that is grounded. Can shield electronics from electromagnetic interference (EMI). 

* **Air Gap**
<br>The physical and logical separation of a network from other networks. Designed to prevent unauthorized data transfers to and from the network. However, data can be moved by other means. 

* **Screened Subnet**
<br>Previously known as a demilitarized zone (DMZ). It is a concept in networking to indicate a zone where access controls are not as strict as the inside of the network. 

* **Protected Cable Distribution**
<br>The process of protecting cables from physical damage by encasing it in a metal tube or concrete pipe. Also can involve shielding to prevent EMI. 

## Secure Areas
Areas where specific preventative measures are taken to control access.

* **Air Gap**
<br>Air-gapped networks do not have connections to outside networks. Extends to both physical, and wireless connections. Protects a computer or network from outside influences, or to keep data from leaving the system. 

* **Vault**
<br>A secured area designed to provide a specific level of security for what is stored inside. 

* **Safe**
<br>A physical storage device used to restrict access to an item to only authorized individuals that know the code. Next step up from secure cabinets or enclosures.

* **Hot and Cold Aisles**
<br>A method of laying out a data center where all intake fans on equipment face the cold aisle and all exhaust fans face the opposite aisle. The hot/cold air should never mix.

## Secure Data Destruction
Data destruction and media sanitization methods are important to prevent unauthorized people from accessing data. 

* **Burning**
<br>Process of shredding the drive, and then putting it into an incinerator. 

* **Shredding**
<br>The physical destruction of an item by tearing it into many small pieces. Commonly used for discarding important documents.

* **Pulping**
<br>Process by which paper fibers are suspended in a liquid an recombined into new paper. This removes all the ink from the paper.

* **Pulverizing**
<br>Physical destruction using excessive physical force to break an item into unusable pieces. Also applies to encrypting data on a drive, and then deleting the key. 

* **Degaussing**
<br>Process of magnetically destroying the data on a drive using a very strong magnetic field. 

* **Purging**
<br>A method of permanently removing data from a storage space so it can be reused. Instead of marking the data as deleted, the data is completely erased.

* **Third-Party Solutions**
<br>Vendors can offer cheap destruction of media. However, thorough contracts must be worked out, and the security of the vendor should be assessed properly. 

# Ch.16 - Cryptographic Concepts
## General Cryptographic Concepts
* **Plaintext**
<br>Text in its raw form, like this GitHub page.

* **Encrypting**
<br>Hiding information to ensure nobody can read it except the individual the message was meant for.

* **Cipher**
<br>Shifting of letters to make text seemingly unreadable.

* **Ciphertext**
<br>Plaintext that has ben encrypted, commonly uses an algorithm and a key. 

### Fundamental Methods
Cryptography utilizes encryption to protect confidentiality, a hash for integrity, digital signatures to manage [nonrepudiation](https://csrc.nist.gov/glossary/term/non_repudiation#:~:text=NIST%20SP%20800%2D57%20Part,deny%20having%20process%20the%20information%20.), and other special techniques such as key exchanges.

## Cryptographic Concepts Continued
* **Digital Signatures**
<br>A cryptographic mechanism designed to demonstrate authenticity and identity associated with a message. Also protects integrity using PKI technology. 

* **Key Length**
<br>Some algorithms have fixed key lengths while some do not. Generally, a longer key is more secure, but takes more computing power to process.

* **Key Stretching**
<br>Process of adding iterative rounds of computation to a key to make it more secure. 

* **Salting**
<br>A high entropy piece of data that is added to a short piece of data before hashing. 

* **Hashing**
<br>Commonly used encryption methods used to represent text with a digest or fixed length string of characters, commonly called a message authentication code (MAC). Hash-based MAC (HMAC) is a hash function + a shared secret to generate the hash. A collision attack is where two messages have the same hash, which compromises the integrity of the message. 

* **Key Exchange**
<br>The process of sharing a key with the other party, which is very important in symmetric encryption. Out-of-band key exchange is when the key is not sent over the network. An in-band key exchange is when the key is sent over the network, susceptible to MITM attacks. An example of a in-band key exchange is a [Diffie-Hellman key exchange](https://www.techtarget.com/searchsecurity/definition/Diffie-Hellman-key-exchange).

* **Elliptic Curve Cryptography** (ECC)
<br>[ECC](https://avinetworks.com/glossary/elliptic-curve-cryptography/) works on the basis of elliptic curves. The usefulness of this is that, given a line placed across the curve, adding the two points of intersection together will land you on a third spot on the curve. The equation does not take much computational power, making this a good fit for low power devices. Also useful in key exchanges. Also involves:
* Elliptic Curve Diffie-Hellman Ephemeral (ECDHE)
* Elliptic Curve Digital Signatures Algorithm (ECDSA)

* **Perfect Forward Secrecy**
<br>A property of PKI in which a key derived from another key is not compromised, even if the originating key is compromised in the future.

* **Quantum Cryptography and Quantum Key Distribution** (QKD)
<br>Use of quantum computing hardware to perform encryption and decryption processes. Also involves QKD, which does not actually encrypt communication but provides a means for users to securely distribute keys for encryption.

* **Ephemeral Keys**
<br>Cryptographic keys that are only used once after being generated. When used in a Diffie-Hellman scheme, it is called an Ephemeral Diffie-Hellman (EDH) key exchange, which provides perfect forward secrecy. (Also related to ECDHE above).

* **Blockchain**
<br>A list of records where each addition to the list is done by a cryptographic algorithm. Provides resistance to modification. Supports cryptocurrency, but more importantly, public ledgers (I think this relates to NFTs). 

## Modes of Operations
As it relates to preventing identical blocks of data from looking identical when encrypted.

* **Authenticated**
<br>Authenticated encryption with associated data (AEAD) is a form of encryption that provides confidentiality and authenticity.

* **Unauthenticated**
<br>Uses a non-identity-based source for the entropy element for subsequent blocks. In cipher block chaining (CBC), each block is XORed with the pervious ciphertext block before being encrypted. To obfuscate the first block, an IV is XORed against the first block. Cannot utilize multithreading, and a plaintext block can be recovered from two adjacent blocks of ciphertext ([POODLE attack on SSL](https://www.acunetix.com/blog/web-security-zone/what-is-poodle-attack/)).

* **Counter Mode** (CTM)
<br>Uses a "counter" function to generate a nonce that is used for each block encryption. Takes the nonce, encrypts it with the key, and then [XOR](https://www.101computing.net/xor-encryption-algorithm/) it with plaintext. Each block is done independently, which allows multithreading. [GCM](https://www.ibm.com/docs/en/zos/2.3.0?topic=operation-galoiscounter-mode-gcm) is an extension of CTM which adds authentication. 

## Cipher Suites
Refers to a set of algorithms used together in cryptography. An example is TLS.

* **Block**
<br>Block ciphers operate on data in a series of blocks, one block at a time. In TLS 1.3, this includes ciphers that can support AEAD operations, which rules of CBC versions of AES. 

* **Stream**
<br>Operates on streams of data. Takes place one byte at a time, and uses a XOR function with a pseudorandom key. 

## More Cryptographic Topics
* **Symmetric vs. Asymmetric**
<br>Symmetric encryption is fast, but does not include perfect forward secrecy. Asymmetric encryption is slower, but does provide perfect forward secrecy. A common method of encryption utilizes asymmetric encryption to send a symmetric key securely. 

* **Lightweight Cryptography**
<br>A specialized suite of cryptographic algorithms that designed to operate on less powerful devices (IoT).

* **Steganography**
<br>Process of hiding data within other data. For example, hiding a text message inside an image, video, or audio file.

* **Homomorphic Encryption**
<br>A set of algorithms that allows for data in use to be processed without the need to decrypt the data.

## Common Use Cases
* **Low-Power Devices**
<br>Portable devices will use solutions like ECC that require less computational power.

* **Low-Latency Operations**
<br>Operations that have extreme time constraints will use methods like stream ciphers.

* **High-Resiliency Systems**
<br>Systems that have the ability to resume normal operations after an external disruption will require cryptographic flexibility.

* **Support for Confidentiality**
<br>Protecting data from unauthorized reading.

* **Support for Integrity**
<br>Integrity of data is needed, especially during transfers of said data. Message authentication codes (MACs) supported by hash functions support integrity.

* **Support for Obfuscation**
<br>Protecting data from casual observation. 

* **Supporting Authentication**
<br>The ability of a cryptographic function that demonstrates the identity of a party. For example, validating that an entity has a specific private associated with a public key.

* **Support for Nonrepudiation**
<br>The ability of a cryptographic function to verify that a message has been sent and received so that either party cannot refute the sending or delivery of information.

## Limitations
* **Speed**
<br>Generally, increased complexity leads to decrease in speed of encryption/decryption. ChaCha20 is a faster speed compared to AES.

* **Key Size**
<br>Longer keys take longer to generate, but are more secure.

* **Weak Keys**
<br>As it relates to the strength of the algorithm, even longer keys can be considered weak. This applies to DES, RC4, IDEA, Blowfish, and GMAC.

* **Time**
<br>As it related to brute forcing encryption with every possible key. If the time it takes to brute force an algorithm is longer than a human lifespan, it is generally considered secure. 

* **Longevity**
<br>The need to consider future advancements in computer when selecting a cryptographic algorithm. An algorithm that is very secure today may not be secure at all in 10 years.

* **Predictability**
<br>The randomness function of a cryptographic algorithm eliminates predictability. Knowing one number should not allow you to computer later numbers.

* **Reuse**
<br>Reusing cryptographic keys is a very bad practice. IVs should be long so that the chance that it repeats is very low. WEP was a victim of this.

* **Entropy**
<br>Measure of uncertainty or randomness associated with a series of values. Also measures how hard it would be to guess a value.

* **Computational Overhead**
<br>The amount of computing power that is required by an algorithm. 

* **Resource vs. Security Constraints**
<br>Revolves around questions of computing resources available and how secure the data needs to be.

* **Weak/Depreciated Algorithms**
<br>Algorithms that have been known to be susceptible to attacks, such as collision and brute force attacks, should never be used on real data.