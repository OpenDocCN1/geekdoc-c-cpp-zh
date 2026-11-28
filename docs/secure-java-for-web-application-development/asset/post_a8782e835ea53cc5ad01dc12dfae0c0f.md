
- 6.3.1 Threat Profiling....................................................117
- 6.3.2 Threat Modeling......................................................120
- 6.4 Risk Mitigation Strategy—Formulation of Detailed Security Features for Panthera's E-Commerce Application ....................120
  - 6.4.1 Authentication and Authorization ....................................120
    - 6.4.1.1 Role-Based Access Control.......................................121
    - 6.4.1.2 Password Management and Policy................................123
    - 6.4.1.3 Session Management..............................................124
    - 6.4.1.4 Storage of User Credentials.....................................124
    - 6.4.1.5 Other Measures....................................................124
  - 6.4.2 Cryptographic Implementation for Panthera's E-Commerce Application ....................................................125
    - 6.4.2.1 Encryption for Data at Rest.....................................125
    - 6.4.2.2 Encryption for Data in Transit..................................126
    - 6.4.2.3 Encryption Key Management.......................................126
  - 6.4.3 Logging....................................................................126
  - 6.4.4 Secure Coding Practices..............................................127
    - 6.4.4.1 Input Validation and Output Encoding............................128
    - 6.4.4.2 Secure Database Access............................................128
    - 6.4.4.3 Error Handling......................................................128
- 6.5 Summary......................................................................128

## SECTION III BUILDING A SECURE JAVA WEB APPLICATION

## 7 Developing a Bulletproof Access Control System for a Java Web Application ..... 131

### 7.1 Overview of Access Control Systems....................................131

- 7.1.1 A Brief History/Evolution of Access Control Mechanisms...........131
- 7.1.2 An Overview of Access Control.....................................132
  - 7.1.2.1 Authentication...................................................132
  - 7.1.2.2 Authorization....................................................133
  - 7.1.2.3 Accountability...................................................134
- 7.1.3 Access Control Models...............................................134
  - 7.1.3.1 Discretionary Access Control...................................134
  - 7.1.3.2 Mandatory Access Control.......................................134
  - 7.1.3.3 Role-Based Access Control......................................135

### 7.2 Developing a Robust Access Control System for Web Applications......135

- 7.2.1 Attacks against Web Application Access Control....................135
  - 7.2.1.1 Session Hijacking................................................136
  - 7.2.1.2 Cross-Site Request Forgery.....................................136
  - 7.2.1.3 Session Fixation.................................................136
  - 7.2.1.4 Man-in-the-Middle................................................137
  - 7.2.1.5 Forcible Browsing................................................137
- 7.2.2 User Credentials—Usernames and Passwords..........................137
- 7.2.3 Session—Maintaining a Secure State for Web Applications ........140
- 7.2.4 Authorization—Effective Authorization for a Web Application.....142
- 7.2.5 Other Best Practices..................................................142

### 7.3 Security Compliance and Web Application Access Control................143

- 7.3.1 PCI-DSS....................................................................143
  - 7.3.1.1 Requirement 7: Restrict Access to Cardholder Information by Business Need-to-Know............................................................143
  - 7.3.1.2 Requirement 8: Assign a Unique ID to Each Person with Computer Access............................................................................143

### 7.4 Implementing a Secure Authentication and Authorization System for a Java Web Application...............................................................................145

- 7.4.1 Java Security Overview............................................................145
- 7.4.2 Java Authentication and Authorization Services........................146
- 7.4.3 JAAS Core..............................................................................147
  - 7.4.3.1 Common Classes....................................................................147
  - 7.4.3.2 Authentication Classes and Interfaces.................................150
  - 7.4.3.3 Authorization Classes and Interfaces....................................152
- 7.4.4 Process of Authorization..........................................................153
- 7.4.5 Process of Authorization..........................................................153
  - 7.4.5.1 Privileged Block of Code for Authorized Subject: doAsPrivileged().............................................................................154

### 7.5 Summary......................................................................................155

## 8 Application Data Protection Techniques ........................................157

### 8.1 Overview of Cryptography..............................................................157

- 8.1.1 Evolution of Cryptography..........................................................157
- 8.1.2 Cryptography—Terminology and Definitions...............................158
  - 8.1.2.1 Encryption and Decryption......................................................159
  - 8.1.2.2 Cryptosystem...........................................................................160
  - 8.1.2.3 Key and Keyspace....................................................................160
  - 8.1.2.4 Substitution and Transposition................................................160
  - 8.1.2.5 Initialization Vector................................................................160
  - 8.1.2.6 One-Way Hash Functions........................................................161
  - 8.1.2.7 MAC/HMAC..............................................................................162
- 8.1.3 Symmetric and Asymmetric Cryptography....................................162
- 8.1.4 Block Ciphers and Stream Ciphers..............................................165
- 8.1.5 Block Cipher Modes of Encryption..............................................165
  - 8.1.5.1 Electronic Code Book (ECB).....................................................165
  - 8.1.5.2 Cipher Block Chaining..............................................................166
  - 8.1.5.3 Cipher Feedback........................................................................167
  - 8.1.5.4 Output Feedback........................................................................167
  - 8.1.5.5 Counter....................................................................................168
- 8.1.6 Crypto Attacks............................................................................168
  - 8.1.6.1 Brute-Force Attack....................................................................169
  - 8.1.6.2 Known Plaintext........................................................................169
  - 8.1.6.3 Ciphertext Only..........................................................................169
  - 8.1.6.4 Chosen Plaintext and Chosen Ciphertext....................................170
  - 8.1.6.5 Meet-in-the-Middle Attack........................................................170
  - 8.1.6.6 Side-Channel Attacks..................................................................171
  - 8.1.6.7 Linear and Differential Cryptanalysis........................................171
  - 8.1.6.8 Birthday Attack........................................................................171
