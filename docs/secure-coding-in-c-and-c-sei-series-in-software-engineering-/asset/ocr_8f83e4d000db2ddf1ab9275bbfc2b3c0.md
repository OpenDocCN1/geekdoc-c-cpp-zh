![](bbox=[0.0, 0.0, 1.0, 0.32])

# Figure 1.4. Security concepts, actors, and relationships

Programs are constructed from software components and custom-developed source code. Software components are the elements from which larger software programs are composed [Wallnau 2002]. Software components include shared libraries such as dynamic-link libraries (DLLs), ActiveX controls, Enterprise JavaBeans, and other compositional units. Software components may be linked into a program or dynamically bound at runtime. Software components, however, are not directly executed by an end user, except as part of a larger program. Therefore, software components cannot have vulnerabilities because they are not executable outside of the context of a program. Source code comprises program instructions in their original form. The word source differentiates code from various other forms that code can have (for example, object code and executable code). Although it is sometimes necessary or desirable to analyze code in these other, nonsource forms (for example, when integrating components from third parties where source code is unavailable), we focus on source code because a principal audience for this book is software developers (who normally have access to the source code).

Figure 1.4 also shows relationships among actors and artifacts. These roles vary among organizations, but the following definitions are used in this book:

+   - A programmer is concerned with properties of source code such as correctness, performance, and security.
+   - A system integrator is responsible for integrating new and existing software components to create programs or systems that satisfy a particular set of customer requirements.
+   - System administrators are responsible for managing and securing one or more systems, including installing and removing software, installing patches, and managing system privileges.
+   - Network administrators are responsible for managing the secure operations of networks.
+   - A security analyst is concerned with properties of security flaws and how to identify them.
+   - A vulnerability analyst is concerned with analyzing vulnerabilities in existing and deployed programs.
+   - A security researcher develops mitigation strategies and solutions and may be employed in industry, academia, or government.
+   - The attacker is a malicious actor who exploits vulnerabilities to achieve an objective. These objectives vary depending on the threat. The attacker can also be referred to as the adversary, malicious user, hacker, or other alias.

# Security Policy

A security policy is a set of rules and practices that are normally applied by system and network administrators to their systems to secure them from threats. The following definition is taken verbatim from RFC 2828, the Internet Security Glossary [Internet Society 2000]:

> **Security Policy**
> 
> A set of rules and practices that specify or regulate how a system or organization provides security services to protect sensitive and critical system resources.