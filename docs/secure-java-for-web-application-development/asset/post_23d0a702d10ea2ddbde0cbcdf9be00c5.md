
### Table 6.3 (continued) Threat Profiles for Panthera's E-Commerce Application

| Asset Name | Threat Actor | Threat Access | Threat Description | Threat Motive | Threat Outcome |
|---|---|---|---|---|---|
| Customer information (customer order information) | Application administrative user | | Disgruntled employee in the organization might modify or destroy customer order numbers and cause a great deal of operational hindrance to Panthera | Deliberate | Loss of integrity and availability of customer order information |
| Inventory information | Attacker (external) | | Attacker may gain access to the administrative interface of the application to modify or destroy inventory information | Deliberate | Loss of integrity and availability of inventory information |
| Gift card information | Application administrative user | | Application administrative user having access to gift card information might use the information for his/her own benefit and cause heavy financial losses for Panthera | Deliberate | Loss of confidentiality |

### 6.3.2 Threat Modeling

As we already know, the threat-modeling process aims at answering the _how_ part of threat, to understand the threats and their effects on a Web application and its environment. While threat profiling is a basic understanding of the threats and their potential effects on the Web application, threat modeling becomes a technical phase that details the various vulnerabilities and exploits to understand how the critical information assets in the Web application may be breached. The threat-modeling phase also aims at capturing the impact by capturing details of its severity and ease of attack. This information is required while framing an appropriate protection strategy for the Web application subsequently. Let us now explore the threat models for a single threat profile identified by Panthera. The threat models will be categorized based on the severity of the exploit. The high-severity threat models for the threat profile are listed in Table 6.4. Threat models for all the other identified threat profiles and scenarios may be developed in a similar manner.

The medium-severity threat models for the threat profile are listed in Table 6.5, while the low-severity threat models are listed in Table 6.6.

## 6.4 Risk Mitigation Strategy—Formulation of Detailed Security Features for Panthera's E-Commerce Application

Risk mitigation strategy essentially requires that controls for the critical information assets be ascertained, formulated, and designed based on the results of the threat-profiling and threat-modeling processes. During the threat-modeling phase, several possible vulnerabilities have been listed as the cause for the exploit scenarios envisioned. Controls need to be designed, developed, and tested based on these vulnerabilities. However, it must be noted that application design and specifications might undergo change during the course of the application development life cycle. At these points, it may be necessary to revisit the risk assessment performed earlier and update it as necessary.

The risk mitigation strategy for Panthera takes into consideration the results of the threat-modeling process, industry best practices for Web application security, and some of the specific applicable requirements of the PCI-DSS and PA-DSS, as they are applicable security compliance standards for Panthera's business.

### 6.4.1 Authentication and Authorization

_Authentication_ can succinctly defined as the mechanism by which systems can recognize their users. Authentication aims at identifying the users of a system, validating whether or not they are actually part of the system, and ensuring that they are who they claim to be. Authentication is generally established through the use of “usernames” and “passwords,” where usernames are used to identify the user and passwords are used as means of proving the user's identity. The concept and implementation of authentication and authorization processes will be dealt with in detail in Chapter 7.

Based on the threat-modeling process and compliance requirements, authentication and authorization are key elements in Web application security. Some of the functionality that is to be incorporated as part of the authentication and authorization mechanism of Panthera's e-commerce application has been drawn from security compliance requirements and industry best practices,

### Table 6.4 High-Severity Threat Models for Threat Profile (Threat Profile/Scenario: Attacker Can Use the User Accounts of Other Legitimate E-Commerce Users of the Application)

| Exploit | Possible Vulnerabilities | Severity of Exploit |
| :--- | :--- | :--- |
| SQL injection—The attacker may craft SQL queries using the input of the application and gain access to the user database containing usernames and passwords, from where all user accounts are exposed to the attacker. The attacker might also gain access to administrative user accounts by perpetuating this attack, as the user information for administrators will also be stored in the same database. | Lack of input validation at the server level<br>Lack of parameterized SQL requests to the database<br>Passwords for user accounts are stored in an unencrypted manner in the database<br>Information leakage—Error messages displayed with database query information and full stack trace.<br>Application configured to use administrator account for database access | High—The attacker can compromise the entire database by gaining access to it. Not only is sensitive data exposed to the attacker, but the database is also available for the attacker. This leads to a complete compromise of the database. |
| Stored cross-site scripting—Attacker can enter malicious JavaScript into the user remarks input area of the application. The user remarks area is present for every product sold on Panthera's e-commerce application, for the purposes of ratings and product testimonials. Malicious JavaScript may cause anything from denial of service to session hijacking. | Lack of input validation for data at the server level<br>Lack of output encoding | High—Stored cross-site scripting is a more debilitating attack, as most users of the application may be affected by it. The attacker might inject the malicious JavaScript, which might redirect users from the application to another site. Crafted JavaScript could also cause the Web server to crash with overwhelming requests, thereby causing denial of service. |

in addition to the results of the threat-modeling process. The authentication and authorization requirements for Panthera's e-commerce application are implemented based on the following:

- Role-based access control
- Password management and policy
- Session management
- Storage of user credentials
- Other measures

### 6.4.1.1 Role-Based Access Control

Role-based access control (RBAC) is an access control system where the authorization to specific resources in a system is given based on the roles that are performed by an individual in the organization. For instance, the users performing the accounting and billing function of Panthera only

### Table 6.5 Medium-Severity Threat Models for Threat Profile

| Exploit | Possible Vulnerabilities | Severity of the Exploit |
|---|---|---|
| Reflected cross-site scripting—The attacker may find a reflected XSS vulnerability in the Web application and be able to propagate phishing emails where unsuspecting customers would provide the attacker with session information, thereby compromising their accounts on the e-commerce site. | Lack of input validation for data at the server level Lack of output encoding | Medium—The attacker may be able to steal sessions of some users in the system and gain access to their user profiles, passwords, and transaction history and perform actions on their behalf. |
| Session tampering—The attacker may be able to guess session IDs for different users and be able to gain access to user accounts of different users through session hijacking. | Lack of strong session identifiers Transmission of session identifiers in GET data Session timeout not implemented for idle sessions | Medium—The attacker may be able to steal sessions of some users in the system and gain access to their user profiles, passwords, and transaction history and perform actions on their behalf. The attacker can also gain access to administrative user interface and accounts using this attack. |
| Cross-site request forgery—The attacker may force the logged-on user to execute requests without the user's knowledge, thereby performing actions as the user illegally. | Lack of random request tokens with each request Lack of input validation at the server level. | Medium—The attacker would be able to obtain user information from some users of the e-commerce application. |
| Brute-forcing application password or password guessing—An attacker may be able to brute-force customer passwords or guess several customer passwords if they are easily guessable. | Password strength is not enforced by application. Password strength and complexity has not been enforced by the application. Password management—Application has not implemented password management functionality like password expiration and password resets. | Medium—Most customers, if not aided by the application, use simple passwords like their names or '123456' as passwords. Attackers are well aware of this phenomenon and will exploit weak usernames and passwords to gain access to sensitive information like user account information, transaction history, and stored user credit card information. |
