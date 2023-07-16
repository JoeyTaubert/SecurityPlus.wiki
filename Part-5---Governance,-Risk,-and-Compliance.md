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
## Personnel
Establishment, enforcement, and monitoring of personnel-related policies (personnel management) seeks to avoid human-created security problems. 

* **Acceptable Use Policy** (AUP)
<br>Outlines what the organization considers to be the appropriate use of its resources, computer systems, email, Internet, and networks. The objective of the AUP is to ensure employee productivity while limiting potential liability resulting from inappropriate use of the organization's assets. This includes what is not allowed, what is allowed, and potential consequences. This also includes how the organization monitors its employees. 

* **Job Rotation**
<br>The concept that puts individuals through multiple jobs in an organization. This provides a better perspective on how the organization operates, while also eliminating the possibility of an issue arising from an employee leaving. Also ensures fraudulent activity cannot be sustained. 

* **Mandatory Vacation**
<br>Provides security due to the fact that an employee that never takes their vacation may be participating in nefarious activities. This also can shed light on what activities that employee may be doing, allowing detection of malicious activity. 

* **Separation of Duties**
<br>A principle that no single individual has the ability to conduct transactions alone. This means that, in some cases, a nefarious activity would require another employee to go along with it. Too much of this can cause inefficiency. This also helps spread knowledge amongst multiple people. 

* **Least Privilege**
<br>A fundamental security principle where an object only has the rights and privileges necessary to perform its task. 

* **Clean Desk Space**
<br>A policy that enforces that no sensitive information can be left unsecured in the work area if the employee is not present. This would also apply to things like passwords on sticky notes. 

* **Background Checks**
<br>Can be used to validate previous employment, criminal history, financial backgrounds, and even social media behavior. 

* **Nondisclosure Agreement** (NDA)
<br>A standard corporate document used to explain the boundaries of company secret material and sharing of this information with unauthorized parties. 

* **Social Media Analysis**
<br>Social media can have a few implications in the workplace. It can be used for delivery of malware or social engineering. It can also result in lost time. It can also serve as an information repository for attackers conducting reconnaissance. Use of social media, P2P networking, BitTorrent, and use of other applications are usually addressed in the AUP.

* **Onboarding**
<br>As it relates to security, onboarding is used to ensure that the personnel are aware of and understand their responsibilities when it comes to securing company information.

* **Offboarding**
<br>As it relates to security, all accounts must be terminated (including mobile devices), email accounts should be removed, mobile devices should be collected, and BOYD equipment should have its access to corporate resources removed. 

### User Training
Ensures that users are aware of, and are following, the proper policies and procedures related to their workplace activities. Retraining over time is necessary, and additional training should be used when job roles change. Records of this training should be documented.

* **Gamification**
<br>Use of games to facilitate user training. Enables group training that is situation-based and more fun. 

* **Capture the Flag**
<br>Hands-on computer training where a user is tested to see if they can perform specific actions. 

* **Phishing Campaigns**
<br>Phishing campaigns are series of connected phishing attacks against an organization. This involves internal communication about awareness of phishing is important.

* **Phishing Simulations**
<br>Internally conducted phishing campaigns that are designed to identify who would fall for phishing attacks, and subsequently assign some training on phishing awareness. 

* **Computer-Based Training** (CBT)
<br>Use of a computer program to manage training of users. Usually takes the form of self-paced modules. 

* **Role-Based Training**
<br>This is the concept that training should be tailored to one's role in the company. 

### Diversity of Training Techniques
The concept that everyone learns differently, and that multiple learning methods should be available for training. This would involve a combination of in-person lectures, online content, and practice-based skill development. Outcomes should be tested to ensure the employee understood what they needed to learn.

## Third-Party Risk Management
Managing risk in regards to the third parties that are involved in the business operations.

* **Vendors**
<br>Firms or individuals that supply materials or services to a business. Usually involves items that are purchased that provide value to a business process. 

* **Supply Chain**
<br>A set of firms that operate together to manage the movement of goods and services between firms. Good supply chain management can lower costs, but can risk failure if the chain has issues.

* **Business Partners**
<br>Entities that share a relationship with a firm in their business pursuits. Some reasons would include to share risk, liability, costs, or leverage specialty expertise, etc. Risks and responsibilities between both parties should be understood and agreed to. 

* **Service Level Agreement** (SLA)
<br>A negotiated agreement between parties detailing the expectations between a customer and a service provider. This usually includes characteristics of the quality of a service, but also can include specific security requirements.

* **Memorandum of Understanding** (MOU)
<br>Aka memorandum of agreement (MOA). These are legal documents used to describe a bilateral agreement between parties. It is used to express a set of intended actions between the parties with respect to a common goal. Tends to lack binding powers of a contract. 

* **Measurement Systems Analysis** (MSA)
<br>A field of study that examines measurement systems for accuracy and precision. Helps to understand possible sources of bias, errors, and the factors associated with repeatability and reproducibility. 

* **Business Partnership Agreement** (BPA)
<br>A legal agreement between partners that establishes the terms, conditions, and expectations of the relationship. Can include things like the specifics of sharing profits and losses, responsibilities of each partner, addition and removal of partners, etc. The Uniform Partnership Act (UPA) is a "one size fits all" BPA created by the state, but is not good for most specific partnerships.

* **End of Life** (EOL)
<br>Aka end of support. This is when a manufacturer quits selling an item, and maintenance services/updates are no longer provided. 

* **End of Service Life** (EOSL)
<br>A term used to denote that something has reached the end of its "useful life." Usually occurs because new models have been released. Manufacturers may continue to release security patches for a premium price. 

* **NDA**
<br>As it relates to third parties, this document would outline the limitations of sharing or disclosing company-related information. 

## Data
Data may be shared amongst third parties for the purpose of processing or storage. Control over this data is a significant issue. Questions need to be addressed like who owns the data. 

* **Classification**
<br>Concept that not all data is of equal importance, and that data should be classified into various categories that each have their own requirements for handling. Factors include the data's value to the organization, the impact if the data was lost, laws and regulations that govern its protection, its age, etc. 

* **Governance**
<br>The process of managing the availability, usability, integrity, and security of data in enterprise systems. This is usually exclusively addressed with policy, due to the large number of data owners and users. These policies should control data usage, security, and retention. 

* **Retention**
<br>The management of the data lifecycle with an emphasis on when the data reaches its end of useful life for an organization. Data that is not needed should be removed from the system and properly destroyed. Government regulation can come into play with retention of financial data, health data, and how to properly destroy this data when the time comes. Also needs to take into account legal holds on data. 

## Credential Policies
The processes, services, and software used to store, manage, and log the use of user credentials. Can be through the use of a password manager/vault solution. Nonetheless, policies should be developed so that passwords are handled in a consistent manner.

* **Personnel**
<br>Personnel credential management is part of access and authorization management via a credential policy. This may outline the use of a password manager.

* **Third Party**
<br>Third party credentials should be managed by policies to ensure they are issued when needed, to the correct parties, and revoked appropriately.

* **Devices**
<br>Physical items that require access to a network or enterprise system. Devices also need credentials to access these resources. These credentials usually do not change, so a very long password is created (and expiration of this password is longer). These cannot be cracked, but they could be stolen. Should be monitored for its scope of use.

* **Service Accounts**
<br>Special accounts used to provision permissions for a service, or non-human initiated system activity. Also uses a longer password that does not expire as soon. Should be monitored for its scope of use.

* **Administrator/Root Accounts**
<br>Accounts with elevated privileges. These require additional safeguards and monitoring to ensure they are not being used improperly or maliciously.

## Organizational Policies
Policies, procedures, standards, and guidelines that establish what users and administrators should be doing to maintain the security of the systems and network. Policies are high-level, broad statements of what the organization wants to accomplish. Procedures are step-by-step instructions on how to implement the policy. Standards are mandatory elements regarding the implementation of a policy. Guidelines are the recommendations relating to a policy, but are not mandatory.

* **Change Management**
<br>Used to ensure proper procedures are followed when modifications to the IT infrastructure are made. Uses a process that should include various stages, like requesting a change, review and approval of the change, analysis of consequences of the change, mitigation of these consequences, implementation of the change, and documentation of the process as it relates to the change. This is about the process of applying the change.

* **Change Control**
<br>A subset of change management that is focused on the details of a change and how it is documented. This is about the details of the change.

* **Asset Management**
<br>Policies and processes used to manage the elements of the system, including hardware, software, and the data within the system. Used to ensure enterprise control over assets. Failure to control hardware can result in rogue devices, lost devices, etc. Failure to control software can result in additional vulnerabilities at the system-level. 

# Ch.34 - Risk Management
## Risk Types
Sources of risk

* **External**
<br>Threats that come from outside the organization and begin without access to the system. This extra step of hijacking a system makes external threats easier to detect.

* **Internal**
<br>Threats from inside the organization, such as disgruntled employees or well-meaning employees who make mistakes. These are notable because, for example, if an admin erases a database by accident, it is just the same as a DoS attack.

* **Legacy Systems**
<br>Older pre-existing systems. It might make sense to keep an old system to prevent other dependencies from breaking, but this can both increase costs of maintenance and prevent updating the system to a secure version.

* **Multiparty**
<br>If more than one party is involved in business operations, the other parties must also make determinations of acceptable risk levels. 

* **IP Theft**
<br>Intellectual property (IP) theft is when proprietary information on a product or market is stolen. It can be hard to attribute, and sometimes the only course of action for a victim is to pursue legal action via trade secret and patent protection actions.

* **Software Compliance/Licensing**
<br>Software risk comes from downloading a copy of software from an unknown/untrusted source. It is battled using policies and procedures that prohibit the activity, followed by internal audits to verify compliance.

## Risk Management Strategies
Includes elements of threat assessment, risk assessment, and security implementation concepts. All of this is under the context of business management. The four options are acceptance, avoidance, transference, and mitigation.

* **Acceptance**
<br>Accepting risk is deciding to allow the risk to remain present. However, it can be followed up with some controls like management review or a standardized approval process to ensure the risk is adequately managed.

* **Avoidance**
<br>Avoiding risk may include actions like not deploying something due to a risk it may pose. This also could be altering a configuration so that a risk no longer applies.

* **Transference**
<br>When the risk is covered by another entity. An example of this would be cybersecurity insurance. Additionally, in contracts with cloud service providers or other vendors, they may be responsible for the risk rather than your company.

* **Mitigation**
<br>The application of controls intended to reduce the risk, or impact associated with a risk. 

## Risk Analysis
Exercises that reveal the presence and level of risk across an enterprise. This also might measure potential loss.

* **Risk Register**
<br>A list of the risks associated with a system. It can also contain additional information associated about the risk element, such as probability of occurrence. One reference document is [ISO Guide 73:2009 Risk Management - Vocabulary](https://www.iso.org/standard/44651.html). This standard defines a risk register as a "record of information about identified risks."

* **Risk Matrix/Heat Map**
<br>A visual display of a qualitative risk analysis. This usually involves likelihood on one axis and impact on the other.

* **Risk Control Assessment**
<br>A tool used by the Financial Industry Regulatory Authority (FINRA) to assess a series of risks associated with their member institutions.

* **Risk Control Self-Assessment**
<br>A technique that employs management and staff of all levels to identify and evaluate risks and associated controls. The advantage of this method is the variety of perspectives.

* **Risk Awareness**
<br>Having knowledge of risks and their consequences. 

* **Inherent Risk**
<br>Defined as the amount of risk that exists in the absence of controls. A better explanation would be the current risk level given the existing set of controls. 

* **Residual Risk**
<br>Risk that is not transferred, mitigated, or avoided. The residual risk is the accepted risk. Cannot be eliminated fully, but can be pushed to an accepted level. 

* **Control Risk**
<br>Risks that specifically affect financial reporting.

* **Risk Appetite**
<br>Tolerance for risk. This is the level of risk that a company is comfortable accepting.

* **Regulations That Affect Risk Posture**
<br>Regulations can sometimes be considered risks because not adhering will almost certainly result in a loss. 

## Risk Assessment Types
Methods for analyzing potential risk based on a model. 

* **Qualitative**
<br>Subjective determination of the impact of an event that affects a project, program, or business. Heavily relies on expert judgement. Uses representations like a risk matrix.

* **Quantitative**
<br>Objective determination of the impact of an event that affects a project, program, or business. Heavily relies on historical data and quantitative metrics like SLE, ALE, and ARO. 

### Likelihood of Occurrence
The chance that a particular risk will occur. Can be qualitative or quantitative. Qualitative example would be to define the likelihood on an annual basis. Quantitative example would be ranking based on outcomes. 

## Impact
A measure of actual loss when a risk has been exploited. The Federal Information Processing Standard (FIPS) 199 defines impact as being either high, moderate, or low. Impact can be measured in terms of cost, performance, or any other metric. Can also be categorized based on the CIA triad attribute that is affected.

* **Life**
<br>Injury and loss of life can result when a IT system fails in the context of healthcare or machinery. This should be assessed in the business impact analysis (BIA).

* **Property**
<br>Property damage as a result of an unmitigated risk could be damage to company property, damage to the property of others, or environmental damage in industrial settings. Some malware can destroy computers, which translates to property damage. 

* **Safety**
<br>Computer components that are involved with safety mechanisms can fail as a result of an unmitigated risk. This can lead to unsafe conditions and work stoppages. In extreme cases, this will result in fines and criminal complaints. 

* **Finance**
<br>Cost is one of the main ways that risk is measured. When cost of an exploited risk exceeds the estimate of the residual risk, this directly impacts profit.

* **Reputation**
<br>Corporate reputation is important in marketing. A breach can cost a company from receiving future business, and can have a huge impact on revenue. 

## Quantitative Impact Metrics
* **Asset Value** (AV)
<br>AV is the amount of money it would take to replace an asset.

* **Exposure Factor** (EF)
<br>EF is a measure of the magnitude of loss of an asset.

* **Single-Loss Expectancy** (SLE)
<br>The value of a loss expected from a single event. Is calculated with the following formula: 

SLE = asset value (AV) x exposure factor (EF)

For example, if an asset value for a building and its contents is $1,000,000, and loss of this building would remove half of the capability of the company, SLE would be calculated as $1,000,000 x 0.5 = $500,000

* **Annualized Loss Expectancy** (ALE)
<br>Represents the expect loss over the course of a year, based on how many times the event from the SLE is expected to happen in a year. Is calculated with the following formula:

ALE = SLE x ARO

* **Annualized Rate of Occurrence** (ARO)
<br>A representation of the frequency event over the course of one year. Usually defined by historical data.  

## Disasters
Major events that cause disruptions. It is an external event that cannot be prevented. 

* **Environmental**
<br>Can be weather, lightning, storms, floods, tornadoes, solar flares, etc. While these cannot be controlled, the impact can be mitigated with other controls. This could be making systems resilient, and having safe backups. 

* **Person-Made**
<br>Threats that are attributable to the actions of a person. This can be a hostile action of an attacker, but also can be accidents by users and administrators. For this reason, controls are needed against both accidental and purposeful acts.

* **Internal vs. External**
<br>In many cases, internal procedures can increase the risk-level presented by external risks. 

## Business Impact Analysis (BIA)
BIA is the process and document that addresses the questions associated with the sources of risk and the steps taken to mitigate them in the enterprise. Outlines the potential impact from the loss of a business element. 

* **Recovery Time Objective** (RTO)
<br>The target time that is set for the resumption of operations after an incident. Based on the needs of the business. A shorter RTO usually results in higher costs.

* **Recovery Point Objective** (RPO)
<br>A time period that represents the maximum period of acceptable data loss. It answers the question, how much data can you afford to lose? This would define the frequency of backups.

* **Mean Time to Repair** (MTTR)
<br>A measure of the average time it takes to repair a given failure. Is calculated with the following formula:

MTTR = (total downtime) / (number of breakdowns)

Additionally, availability, or the amount of time a system performs its intended function, can be calculated with the following formula: 

Availability = MTBF / (MTBF + MTTR)

* **Mean Time Between Failures** (MTBF)
<br>A measure of the reliability of a system, it is the average time between system failures. It is calculated with the following formula:

MTBF = operational time / number of failures

* **Functional Recovery Plans**
<br>Functional recovery plans are the transition from business continuity back to normal operations. Driven by functional needs, as more time is allowed for this step. 

* **Singe Point of Failure** (SPOF)
<br>Redundancies, defense in depth, and other methods eliminate SPOFs. However, this comes at an increased cost. With that said, if the alternative is system failure, the cost may make sense. If eliminating a SPOF, say a specialized system, is not possible, it is important for risk management to understand the situation and have this documented.

* **Disaster Recovery Plan** (DRP)
<br>A plan created to manage the business impact of a disaster and to recover from its impacts. 

* **Mission-Essential Functions**
<br>Business functions that, should they not occur or be performed properly, will directly affect the mission of the organization. These functions must be restored first after an impact so that operations can be restored. These are also the functions that should be protected the most.

* **Identification of Critical Systems**
<br>Identification of information systems that support mission-essential functions. These machines should have priority when it comes to implementing defenses to protect systems. These systems should also be restored first during an incident.

* **Site Risk Assessment**
<br>The concept that different sites carry different inherent risk, and that the risk assessment process should be tailored around this idea. 

# Ch.35 - Privacy
## Organizational Consequences of Privacy Breaches
A data breach is when a company loses data that it has stored on its network. It can have multiple effects on a company.

* **Reputation Damage**
<br>This is damage against a brand that leads to customer's shying away from using that brand. 

* **Identity Theft**
<br>When a criminal, using stolen information, assumes the identity of another individual, usually to obtain and use credit in the victim's name. If this data was obtained from a specific business, they can be held partially liable. Businesses will compensate by purchasing identity theft protection services for affected individuals.

* **Fines**
<br>Regulatory agencies can levy fines when regulations are not followed. One example would be the Federal Trade Commission. 

* **IP Theft**
<br>Theft of intellectual property. Can affect businesses drastically if proprietary information about their products is stolen.

## Notification of Breaches
Most governments have enacted laws and directives that dictate the responsibilities of an organization when a breach occurs. These usually define the threshold of a breach, what entities are covered, what the notification requirements are, and other key elements. 

* **Escalation**
<br>A process after a breach has been found that brings it to higher-ups in the company. If a breach is found during an incident response, it needs to be handled separately.

* **Public Notifications and Disclosures**
<br>Includes the laws and regulations requiring public disclosures of information breaches. It is usually safest to follow the most strict rules in the country you reside in.

## Data Types
Classification of data into groups/management labels as to make the protection of those groups simple. These categories are either based on processing concerns/restrictions, or if that data falls under personally identifiable information (PII).

### Classifications
Used so that personnel know whether data is sensitive and so they understand the level of protection required.

* **Public**
<br>Data that can be seen by the public, and has no needed protections with respect to confidentiality. Integrity still needs to be protected. 

* **Private**
<br>Data that, if it were exposed to an unauthorized party, would potentially cause some harm or disruption to the organization. Usually in regards to personal data that an organization has collected.

* **Sensitive**
<br>A generalized term that represents data classified as restricted from general or public release. Usually interchangeable with confidential.

* **Confidential**
<br>Data that, if it were exposed to an unauthorized party, would potentially cause serious harm or disruption to the organization. This could be internal business plan, pricing data, customer data, etc.

* **Critical**
<br>Data that, if it were exposed to an unauthorized party, would potentially cause extreme harm to the organization. This could be trade secrets, proprietary software code, new product designs, etc. Exposure of this information would cause the highest level of loss.

* **Proprietary**
<br>Data restricted to a company because of potential competitive use. This data can be shared with third parties who are not competitors, but they should understand the labeling of the data and that it is not to be shared further.

### Personally Identifiable Information (PII)
Information that can lead to the specific identity of a person. This information is protected by privacy laws. 

* **(Protected) Health Information** (PHI)
<br>The Health Insurance Portability and Accountability Act (HIPAA) regulations define protected health information (PHI) as any information in any medium that is created or received by a health care provider, school or university, etc., that relates to the past, present, or future physical or mental health condition of an individual. HIPAA mandates a series of administrative, technical, and physical security controls for PHI. 

* **Financial Information**
<br>Items such as bank account, loans, and payment amounts are a major source of PII. Can be used against knowledge-based authentication systems, and this information is easily monetized. 

* **Government Data**
<br>Data that is collected by a government during their operation. May include PII, and is still subject to protections like all other PII.

* **Customer Data**
<br>Data collected by an enterprise during operations, usually as the result of a business need. Requires appropriate protections. 

## Privacy-Enhancing Technologies (PETs)
The methods of preserving confidentiality, integrity, and availability of information. 

* **Data Minimization**
<br>Removing all data that is not needed from the information system. Removes the change of that data from being lost in a breach.

* **Data Masking**
<br>Hiding data through substitution of altered values. Can use techniques like character shuffling, encryption, or work or character substitution. This also commonly involves the use of "*" or "x" to redact elements of data. For example, this is used on the first 12 digits of a credit card number.

* **Tokenization**
<br>The use of a random value to take the place of a data element with something of traceable meaning. Protects information from being reused or shared, but protects the repudiation characteristics of the event. Uses randomization as a protection mechanism. It is difficult for attackers to break due to the lack of a connection between the token and the real data. 

* **Anonymization**
<br>Protecting sensitive information by removing identifiers that connect the stored data to an individual. Keeps the connection to the source of the data hidden, while retaining the usefulness of the data. Reversed through data aggregators to collect other possible instances of the data and then, through pattern-matching, de-anonymize the data through cross referencing.

* **Pseudo-Anonymization**
<br>Replacing private identifiers with fake identifiers or pseudonyms. For example, adding three days to the date of birth. This preserves the statistical accuracy and data integrity while also protecting data privacy. This can work on some fields, but other fields should remain unchanged for statistical accuracy. 

## Roles and Responsibilities
Includes data owners, data controllers, data processors, data custodian/steward, and users. All roles and responsibilities are dictated by the data privacy officer (DPO).

* **Data Owners**
<br>A designated individual who defines requirements for security, privacy, retention, and other business functions on a data element. 

* **Data Controller**
<br>Person responsible for how and why data is going to be used by the organization. Also responsible for protecting the privacy and rights of the user. They decide what data is collected, where and how it is used, with whom and how data is shared, and how long the data is kept for and how it is disposed of.

* **Data Processor**
<br>An entity that processes data given to it by the data controller. Their role is to manipulate the data as part of the business process. Can be personnel or systems. They are responsible for developing and implementing IT processes and systems that manage personal data, implementing safeguards on personal data, and using tools and strategies to properly handle personal data.

* **Data Custodian/Steward**
<br>The role responsible for the day-to-day caretaking of data. Their responsibilities and procedures are set by the data owner. 

* **Data Privacy Officer** (DPO)
<br>A C-level executive that is responsible for establishing and enforcing the data privacy policy. They also address the legal and compliance/regulatory issues. Conducts privacy impact assessments (PIAs).

## Other Privacy Concepts
* **Information Lifecycle**
<br>The information lifecycle founds the basis of information management. Different information has a different lifecycle, that is, how the data is collected, used, stored, shared, protected, and destroyed.

* **Impact Assessment**
<br>Privacy impact assessments (PIAs) are used to determine the gap between desired privacy performance and actual privacy performance. Analyzes how PII is handled through business processes, and assesses the risk to the PII during storage, use, and communication. This identifies any issues that would need to be addressed. The process is as follows:
1. Establish PIA Scope
2. Identify Key Stakeholders
3. Document All Contact With PII
4. Review Legal and Regulatory Requirements, Including Any Upstream Contracts
5. Document Gaps and Potential Issues Between Requirements and Practices
6. Review Findings With Key Stakeholders to Determine Accuracy and Clarify Any Issues
7. Create a Final Report for Management

* **Terms of Agreement** (Terms and Conditions)
<br>A set of items both parties agree on before a joint activity. Binds a party to the terms a business wishes to enforce. This includes legal terms, governing law, agreement to operating rules, what services are offered and under what conditions, liabilities, remedies for disagreements, rights to cancel, right to refunds, service level agreements, and more. 

* **Privacy Notice**
<br>An exterior-facing document that describes how the organization collects, uses, retains, and discloses personal information. Aka privacy statement or fair processing statement. Commonly seen as a web cookie notice. Hits on topics like when and why personal information is collected, what information is collected, how it will be protected, what information will be shared, who to contact for questions, how to opt out, etc. 