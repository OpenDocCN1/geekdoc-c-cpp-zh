
## Appendix A: Application Security Guidelines for the Payment Card Industry Standards (PCI-DSS and PA-DSS)

The PCI Standards have acquired an extremely important position in the world of information security and compliance today. The objectives of the standard are to protect sensitive cardholder information stored, processed, or transmitted by organizations all over the world. The PCI Standards are divided into the Payment Card Industry Data Security Standard (PCI-DSS) and the Payment Application Data Security Standard (PA-DSS). The PCI-DSS is the parent standard that is applicable to organizations storing, processing, or transmitting cardholder information, and the PA-DSS applies to commercially resold applications that are part of a card authorization or settlement process. The PCI-DSS consists of 12 requirements encompassing all aspects of information security including network security requirements, access control, encryption and data protection, logging, and log management apart from other measures like risk management, security policies and procedures, physical security, and so on. The PA-DSS is a subset of the PCI-DSS, which only deals with security implementation and documentation requirements for applications that are to be deployed in a cardholder data environment.

Applications are an important aspect of compliance for the PCI Standards. All the security requirements of the standards, such as access control, encryption/data protection, and logging, apply to applications as they are applicable to operating systems, network devices, and so on. We have highlighted relevant sections of the PCI Standards relating to application security in the book. Some of those sections are as follows:

- An overview of the PCI Standards has been provided in Section 5.3.2 where the standards (along with other relevant security compliance standards) have been introduced to the readers. The overview of the standards has been provided and some of the important requirements of the standards in relation to Web application security have been explored.

Section 7.3.1 delves into the Web application access control requirements of the PCI Standards in great depth. The section details specific requirements of the PCI Standards with reference to access control and details the implementation practices for these requirements.

Section 8.2.6 deals with the protection of cardholder data stored by an organization through a Web application. Section 8.2.6.1 details the requirements of the PCI Standards with reference to encryption and other data protection techniques like truncation and hashing for the protection of cardholder information at rest. The section discusses Requirement 3 of the PCI Standards and some implementation practices for the same. The section also explores certain sections of Requirement 4 that necessitate the use of encrypted transmission of sensitive information like cardholder information.

Section 9.3 details the logging and log management implementation for Web applications with reference to the PCI Standards. The various logging requirements as specified by Requirement 10 of the PCI Standards have been explored in depth and implementation practices for the same have been highlighted.

Chapter 11 deals with testing Web applications for security, and Section 11.2.4 extensively deals with the vulnerability assessment and penetration testing requirements of the standard. Requirement 11 of the PCI Standards deals almost exclusively with testing the organization’s IT infrastructure for vulnerabilities and performing penetration tests on a periodic basis. The section details the relevant portions of the standard that describe these requirements and also delves into the implementation practices highlighted in other sections of the chapter.

> Given that Java is the platform of choice for enterprise application development the world over, this book fills a much-needed gap by thoroughly and clearly outlining the security requirements of such a critical platform. I strongly believe that this work will prove invaluable to a wide audience, including Java developers, architects, and students.
> —Kris Gopalakrishnan, CEO, Infosys Technologies Ltd.

> ...a great resource that covers all of the essential topics when building out an application security program.
> —Ed Bellis, CISO, Orbitz Worldwide

Encapsulating security requirements for Web development with the Java programming platform, *Secure Java: For Web Application Development* covers secure programming, risk assessment, and threat modeling—explaining how to integrate these practices into a secure software development life cycle.

From the risk assessment phase to the proof-of-concept phase, the book details a secure Web application development process. The authors provide in-depth implementation guidance and best practices for access control, cryptography, logging, secure coding, and authentication and authorization in Web application development. Discussing the latest application exploits and vulnerabilities, they examine various options and protection mechanisms for securing Web applications against these multifarious threats. The book is organized into four sections:

- 1. Provides a clear view of the growing footprint of Web applications
- 2. Explores the foundations of secure Web application development and the risk management process
- 3. Delves into tactical Web application security development with Java EE
- 4. Defends extensively with security testing of Web applications

This complete reference includes a case study of an e-commerce company facing Web application security challenges, as well as specific techniques for testing the security of Web applications. Highlighting state-of-the-art tools for Web application security testing, it supplies valuable insight on how to meet important security compliance requirements, including PCI-DSS, PA-DSS, HIPAA, and GLBA. The book also includes an appendix that covers the application security guidelines for the PCI Security Standards.

Visit the book’s Web site (http://www.secure-java.com) for video presentations, to contact the authors, and to find out the latest developments in Java security.
