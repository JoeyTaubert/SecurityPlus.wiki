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

# Ch.11 - Secure Application Development, Deployment, and Automation Concepts


# Ch.12 - Authentication and Authorization


# Ch.13 - Cybersecurity Resilience


# Ch.14 - Embedded and Specialized Systems


# Ch.15 - Physical Security Controls


# Ch.16 - Cryptographic Concepts