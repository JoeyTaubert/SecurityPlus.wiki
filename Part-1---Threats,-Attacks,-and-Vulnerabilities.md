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
* **Malware**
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

## Other Attacks
* **Pointer/Object Dereference** 💡
<br>A pointer is a reference to a memory location used by computer languages. Dereferencing a pointer is how the value at the memory location is accessed.

* **Directory Traversal**
<br>These attacks are denoted by encoded symbols for "../.." to move up the directory structure. Can be combined with command injection to change the location that a command executes in.

* **Buffer Overflow**
<br>When the input buffer that is used for a program input is overwritten with data that is larger than the buffer can hold. Can have effects ranging from system crash to code execution.

* ****
<br>

# Ch.4 - Network Attack Indicators


# Ch.5 - Threat Actors, Vectors, and Intelligence Sources 


# Ch.6 - Vulnerabilities


# Ch.7 - Security Assessments


# Ch.8 - Penetration Testing