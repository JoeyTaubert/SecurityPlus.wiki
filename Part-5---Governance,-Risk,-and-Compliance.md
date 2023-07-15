# Ch.31 - Security Controls
* **Security Controls**
<br>Mechanisms employed to minimize exposure to risk and mitigate the effects of loss. 

## Categories
* **Managerial**
<br>Controls based on overall risk management. Ex. risk assessments, security audits, planning.

* **Operational**
<br>A policy or procedure used to limit security risk. Implemented and executed by people. Ex. physical and environmental protection, configuration management, maintenance, awareness and training, incident response.

* **Technical**
<br>A control that uses technology to address a physical security issue. Implemented and executed by the information system. Ex. authentication, access control, accountability, and system protection. 

## Control Types
* **Preventative**
<br>A control that prevents specific actions from occurring. This is any control that is put in place before an event as to keep it from occurring. Ex. a mantrap prevents tailgating.

* **Detective**
<br>A control that facilitates the detection of a physical security breach. This could be an alarm, or an IDS.

* **Corrective**
<br>A control used after an event as to minimize the extent of damage. This would include load balancing, backups, etc. 

* **Deterrent**
<br>A control that serves to discourage the attacker by reducing the likelihood of success from the attacker's perspective. These controls may increase the cost for an attacker, or could be laws that increase the punishment/risk. Ex. proper lighting at night, or use of salts to increase the cost of creating a rainbow table.

* **Compensating**
<br>A control that is put in place to reduce the risk of something when there is no control available to directly address the threat.

* **Physical**
<br>A control that prevents specific physical actions from occurring. One example could be bollards. 

# Ch.32 - Regulations, Standards, and Frameworks
## Regulations, Standards, and Legislation
* **General Data Protection Regulation** (GDPR)
<br>GDPR specifies requirements for collecting personal information in the European Union. Also provides protections for new individual rights like Right to Information, Right to Access, Right to Rectification, Right to Restrict Processing, Right to Object, Right to Erasure, and Right to Data Portability. Also specifies requirements for international data transfers through the appointment of a Data Protection Officer (DPO), Binding Corporate Rules (BCRs), and Model Contract Clauses (MCCs) aka Standard Contractual Clauses (SCCs), and legally binding documents.

* **National, Territory, or State Laws**
<br>Can get complicated when it comes to unauthorized entry into and use of computer resources for criminal activities. If this all happens within one state, state laws can apply. If it happens in multiple state, national laws would apply. If it happens in multiple countries, international laws would apply. In the U.S., most unauthorized actions on computer systems were made criminal under the Electronic Communications Privacy Act (ECPA) of 1986. The current standard is the Computer Fraud and Abuse Act (CFAA) of 1986, amended by the USA PATRIOT ACT and the Identity Theft Enforcement and Restitution Act. There are some other specific acts that were put in place, like the Sarbanes-Oxley Act (SOX) for publicly traded financial firms. 

* **Payment Card Industry Data Security Standard** (PCI DSS)
<br>A private sector initiate to protect payment card information between banks and merchants. Includes six control objectives spanning twelve requirements. Fines up to $500,000 are not uncommon. PCI defines two types of information, cardholder data and sensitive authentication data. Generally, storage of sensitive authentication data is not allowed under PCI DSS. 

## Key Frameworks
Frameworks are a means of assessing the path through a maze of regulatory requirements and how they relate to risk management.

* **Center for Internet Security** (CIS)
<br>CIS is a nonprofit organization that serves the cybersecurity community. IT governs CIS controls, which are a top 20 list of baseline security controls. CIS also provides benchmarks for hardening many technical items.

* **National Institute of Standards and Technology Risk Management Framework/Cybersecurity Framework** (NIST RMF/CSF)
<br>NIST provides recommended strategies to the U.S. government and others on how to handle cybersecurity related issues. RMF addresses the management of organizational risk. CSF is designed to assist organizations in the early stages of planning their cybersecurity posture, and it has five functions: identify, protect, detect, respond, and recover. The third leg of NIST is the National Initiative for Cybersecurity Education (NICE) Cybersecurity Workforce Framework. This frameworks attempts to define cybersecurity education, training, and workforce development needed to create the necessary cybersecurity workforce.

* **International Organization for Standardization 27001/27002/27701/31000** (ISO)
<br>ISO 27001 is the international standard for defining an information security management system (ISMS). ISO 27002 is a document that defines security techniques and a code of practice for information security controls. ISO 27701 is a privacy extension on the former standards, and add requirements to establish and maintain a privacy information management system. ISO 31000 series is a set of guidelines, principles, framework, and processes for managing all risk, including but not at all limited to cybersecurity. 

* **SSAE SOC 2 Type I/II**
<br>Statement of Standards for Attestation Engagements (SSAE) is a set of auditing standards set by the American Institute of Certified Public Accountant (AICPA). SOC standards for Service Organization Controls. The SOC 2 report focuses on the internal controls at an organization related to compliance or operations, and uses five trust principles as a basis: security, confidentiality, processing integrity, availability, and privacy. A Type I report evaluates whether proper controls are in place at a specific point in time, while the Type II report is conducted over a longer period of time to verify operational efficiency and effectiveness of the controls. 

## Cloud Security Alliance (CSA)
Issues the first comprehensive best-practice document for secure cloud computing. The document was called "Security Guidance for Critical Areas of Focus for Cloud Computing," and introduces some critical frameworks, benchmarks, and standards for cloud computing. This includes the Cloud Controls Matrix (CCM), the user credential Certificate of Cloud Security Knowledge (CCSK), the Certified Cloud Security Professional (CCSP) credential, and a security framework for government clouds. 

* **Cloud Controls Matrix** (CCM)
<br>A meta-framework of cloud-specific security controls, mapped to leading standards like ISO 2700X series, NIST SP 800-53, PCI DSS, etc. CCM covers 16 domains over 133 security controls. 

* **Reference Architecture**
<br>The Cloud Security Alliance has an Enterprise Architecture Working Group (EA or EAWG) that has developed the Enterprise Architecture for cloud deployments and services. It is a broad framework that is utilized by security architects to assess where internal IT operations and their cloud providers are in terms of security capabilities. 

## Benchmarks and Secure Configuration Guides 
Guidance for setting up and operating computer systems to a secure level that is documented. Often refers to CIS benchmarks, but can come from manufacturers/vendors. Other sources include NIST's National Vulnerability Database (NVD), NIST's National Checklist Program (NCP) repository, U.S. DoD's Defense Information Security Agency (DISA) Security Technical Implementations Guides (STIGs). 

### Platform/Vendor-Specific Guides
Installation, configuration, and operational guidance provided by the platform or vendor. 

* **Web Server**
<br>Industry leaders are Microsoft's IIS, Apache, and Nginx. Because web servers offer a public facing connection, it is important that these devices are configured and hardened properly. Vendor guidelines are great for these products, but CIS offers some additional guidance. 

* **OS**
<br>As the interface for applications to access the underlying hardware, the OS must be properly configured and hardened. Guidance for this comes from the manufacturer, CIS, and DoD DISA STIGs. 

* **Application Server**
<br>These are the servers that are part of the enterprise that are providing specific tasks for IT systems. For standard services, the manufacturer, CIS, and DoD DISA STIGs have guidance on proper configurations. For in-house software, these servers must be tested thoroughly for security issues. 

* **Network Infrastructure Devices**
<br>Switches, routers, concentrators, firewalls, etc. These devices must be configured properly because a failure at this level can compromise all traffic going in and out of the organization. The biggest risk is misconfigurations in the rulesets. Guidance and best practices should be used when setting up these devices, along with the manufacturers installation guide. Creation of standard policies and procedures for this process are also critical. 

# Ch.33 - Organizational Policies
* ****
<br>

# Ch.34 - Risk Management
* ****
<br>

# Ch.35 - Privacy
* ****
<br>