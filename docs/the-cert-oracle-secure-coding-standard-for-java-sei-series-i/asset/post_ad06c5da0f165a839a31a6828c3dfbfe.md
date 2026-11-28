
## Misplaced Trust

Software programs often contain multiple components that act as subsystems, where each component operates in one or more trusted domains. For example, one component may have access to the file system but lack access to the network, while another component has access to the network but lacks access to the file system. Distrustful decomposition and privilege separation [Dougherty 2009] are examples of secure design patterns that reduce the amount of code that runs with special privileges by designing the system using mutually untrusting components.

While software components can obey policies that allow them to transmit data across trust boundaries, they cannot specify the level of trust given to any component. The deployer of the application must define the trust boundaries with the help of a systemwide security policy. A security auditor can use that definition to determine whether the software adequately supports the security objectives of the application.

A Java program can contain both internally developed and third-party code. Java was designed to allow the execution of untrusted code; consequently, third-party code can operate in its own trusted domain. The public API of such third-party code can be considered to be a trust boundary. Data that crosses a trust boundary should be validated unless the code that produces this data provides guarantees of validity. A subscriber or client may omit validation when the data flowing into its trust boundary is appropriate for use as is. In all other cases, inbound data must be validated.

## Injection Attacks

Data received by a component from a source outside the component’s trust boundary can be malicious and can result in an injection attack, as shown in the scenario in Figure 1–1.

![](img/b6259be037f5d5ecef45363bf3556257_36_0.png)

Figure 1–1. Injection attacks

Programs must take steps to ensure that data received across a trust boundary is appropriate and not malicious. These steps can include the following:

### Validation

Validation is the process of ensuring that input data falls within the expected domain of valid program input. This requires that inputs conform to type and numeric range requirements as well as input invariants for the class or subsystem.

### Sanitization

In many cases, data is passed directly to a component in a different trusted domain. Data sanitization is the process of ensuring that data conforms to the requirements of the subsystem to which it is passed. Sanitization also involves ensuring that data conforms to security-related requirements regarding leaking or exposure of sensitive data when output across a trust boundary. Sanitization may include the elimination of unwanted characters from the input by means of removing, replacing, encoding, or escaping the characters. Sanitization may occur following input (input sanitization) or before the data is passed across a trust boundary (output sanitization). Data sanitization and input validation may coexist and complement each other. See rule IDS01-J for more details on data sanitization.

### Canonicalization and Normalization

Canonicalization is the process of lossless reduction of the input to its equivalent simplest known form. Normalization is the process of lossy conversion of input data to the simplest known (and anticipated) form. Canonicalization and normalization must occur before validation to prevent attackers from exploiting the validation routine to strip away invalid characters and, as a result, constructing an invalid (and potentially malicious) character sequence. See rule IDS02-J for more information. Normalization should be performed only on fully assembled user input. Never normalize partial input or combine normalized input with nonnormalized input.

Complex subsystems that accept string data that specify commands or instructions are a special concern. String data passed to these components may contain special characters that can trigger commands or actions, resulting in a software vulnerability.

These are examples of components that can interpret commands or instructions:

- Operating system command interpreter (see rule IDS07-J)
- A data repository with a SQL-compliant interface
- XML parser
- XPath evaluators
- Lightweight Directory Access Protocol (LDAP) directory service
- Script engines
- Regular expression (regex) compilers

When data must be sent to a component in a different trusted domain, the sender must ensure that the data is suitable for the receiver's trust boundary by properly encoding and escaping any data flowing across the trust boundary. For example, if a system is infiltrated by malicious code or data, many attacks are rendered ineffective if the system's output is appropriately escaped and encoded.

## Leaking Sensitive Data

A system's security policy determines which information is sensitive. Sensitive data may include user information such as social security or credit card numbers, passwords, or private keys. When components with differing degrees of trust share data, the data is said to flow across a trust boundary. Because Java allows components under different trusted domains to communicate with each other in the same program, data can be transmitted across a trust boundary. Systems must ensure that data is not transmitted to a component in a different trusted domain if authorized users in that domain are not permitted access to the data. This may be as simple as not transmitting the data, or it may involve filtering sensitive data from data that can flow across a trust boundary, as shown in Figure 1–2.

Java software components provide many opportunities to output sensitive information. Rules that address the mitigation of sensitive information disclosure include the following:

| Rule | Page |
| :--- | :--- |
| ERR01-J. Do not allow exceptions to expose sensitive information | 263 |
| FIO13-J. Do not log sensitive information outside a trust boundary | 516 |
| IDS03-J. Do not log unsanitized user input | 41 |
| MSC03-J. Never hard code sensitive information | 635 |
| SER03-J. Do not serialize unencrypted, sensitive data | 541 |
| SER04-J. Do not allow serialization and deserialization to bypass the security manager | 546 |
| SER06-J. Make defensive copies of private mutable components during deserialization | 551 |

![](img/b6259be037f5d5ecef45363bf3556257_38_0.png)

Figure 1–2. Filtering data

Interfaces, classes, and class members (such as fields and methods) are access-controlled in Java. The access is indicated by an access modifier (public, protected, or private) or by the absence of an access modifier (the default access, also called package-private access).

Java's type safety means that fields that are declared private or protected or that have default (package) protection should not be globally accessible. However, there are a number of vulnerabilities built in to Java that enable this protection to be overcome such as the misuse of Java reflection. These should come as no surprise to the Java expert because they are well-documented, but they may trap the unwary. For example, a field that is declared public may be directly accessed by any part of a Java program and may be modified from anywhere in a Java program (unless the field is also declared final). Clearly, sensitive information must not be stored in a public field because it could be compromised by anyone who could access the JVM running the program.

Table 1-1 presents a simplified view of the access control rules. An x indicates that the particular access is permitted from within that domain. For example, an x in the “Class” column means that the member is accessible to code present within the same class in which it is declared. Similarly, the “Package” column indicates that the member is accessible from any class (or subclass) defined in the same package, provided that the referring class (or subclass) and the class containing the member were loaded by the same class loader. The same class loader condition applies only to package-private member access.

Classes and class members should be given the minimum possible access so that malicious code has the least opportunity to compromise security. As far as possible, classes should avoid using interfaces to expose methods that contain (or invoke) sensitive code; interfaces should allow only publicly accessible methods, and such methods are part of the public application programming interface (API) of the class. (Note that this is the opposite of Bloch’s recommendation to prefer interfaces for APIs [Bloch 2008, Item 16].) One exception

Table 1-1. Access control rules

| Access Specifier | Class | Package | Subclass | World |
| :--- | :--- | :--- | :--- | :--- |
| Private | x | | | |
| None | x | x | x* | |
| Protected | x | x | x** | |
| Public | x | x | x | x |

*Subclasses within the same package can also access members that have no access specifiers (default or package-private visibility). An additional requirement for access is that the subclasses must be loaded by the class loader that loaded the class containing the package-private members. Subclasses in a different package cannot access such package-private members.
**To reference a protected member, the accessing code must be contained in either the class that defines the protected member or in a subclass of that defining class. Subclass access is permitted without regard to the package location of the subclass.
