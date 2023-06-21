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


# Ch.11 - Secure Application Development, Deployment, and Automation Concepts


# Ch.12 - Authentication and Authorization


# Ch.13 - Cybersecurity Resilience


# Ch.14 - Embedded and Specialized Systems


# Ch.15 - Physical Security Controls


# Ch.16 - Cryptographic Concepts