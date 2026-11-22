
port assignments recorded with the appropriate authorities, so some services are often available through a well-known port number. HTTP, for instance, uses port 80, while HTTPS utilizes port 443. When provided over TCP/IP, Apple Filing Protocol utilizes port 548, and there are many more common assignments in use, representing a significant portion of the protocol’s 65535 available ports.

The 32-bit addressing mechanism used by IPv4 only permits around 4.3 billion different addresses. Add to that the fact that significant areas of these addresses are restricted from general use exclusively as local-network private addresses or for other communication, such as multicast IP, and it’s not unexpected that we’ve run out. Early in 2012, service providers picked up the last available IPv4 addresses. The solution is the current implementation of IPv6, the most recent standard version. This upgrade employs a 128-bit addressing method, which is predicted to outlast the lives of everyone living now by a significant margin. From the software’s perspective, the only difference is how an address is given.

## AUTHENTICATION

Using two techniques, the URL connection tells its delegate of an authentication challenge. First, it will determine if the built-in credential storage is used to automatically search up login information by invoking –connection:shouldUseCredentialStorage. When the connection is initiated, shouldUseCredentialStorage is true. The connection will presume that the response is YES if the delegate does not implement this method.

This value will be used to generate a default challenge response if an authentication challenge is received from a remote service. This answer may already include valid credentials if the credential storage is accessed. If implemented, the –connection:willSendRequestForAuthenticationChallenge: method of the delegate will provide data on the challenge and any relevant stored credential that the system will try to use to satisfy the challenge. This is the most common technique for adding credentials to the store for subsequent usage. Thus, we should typically implement it.

The second argument is an instance of NSURLAuthenticationChallenge, which contains all known information on the challenge. We may identify the authentication mechanism, the suggested credential (if one was accessible from the store or if a protocol supports a common “anonymous” credential), the number of prior unsuccessful tries, and more using this object.

For instance, we can access an NSURLProtectionSpace object that describes the domain against which the credential is applied; this typically refers to the host, port, and protocol used and (depending on the protocol) may also specify a realm to restrict the authentication's applied scope further. For example, a conventional HTTP connection would provide a protocol of HTTP, a host of www.apple.com, and a port of 80 (the default port for HTTP services).

An example realm for HTTP may be a subfolder: presumably, most of the host is available, but accessing www.testsite.com/secure/ needs a credential. In this case, the realm would be “secure” since the credential would only provide access to objects inside the folder resource. The protection space also offers data such as the certificate trust chain for a secure connection and information on whether the credential will be transferred securely. We may use any of these to determine whether or not to return a valid credential to the server.

The essence of the issue is the generation of an NSURLCredential object. To authenticate against a service, we must generate a credential and present it to the sender of the authentication challenge, available through the -sender method. The authentication challenge sender is any object that conforms to the protocol NSAuthenticationChallengeSender, which defines the methods.

## DIFFERENCE BETWEEN OBJECTIVE AND OTHER LANGUAGES

### C AND OBJECTIVE-C

| C Language | Objective-C |
| --- | --- |
| It is a language based on procedures. Problems are resolved sequentially. | The computer language Objective-C is an object-oriented language. It provides syntax and semantics to enable an object-oriented programming language. It does not, however, enable multiple inheritance properties. |
| C language may be referred to as Objective-C's subset | Objective-C is the superset of the C programming language. It also has classes and objects in addition to the C programming language. |
| The C language's pointers are susceptible to security threats. It is fundamentally a low-level language that is too similar to assembly language. | Objective-C utilizes null pointers and is hence type-safe compared to C. Objective-C is a high-level programming language that combines C with Smalltalk messaging style. |
| The C programming language does not provide classes. Bjarne Stroustrup created the C++ programming language to bring object-oriented capabilities such as classes to the C programming language. | Objective-C is an object-oriented programming language that supports classes and a dynamic runtime. |
| It uses a top-down programming methodology. | It uses a bottom-up programming methodology. |
| Large program code is broken down into smaller chunks called functions in this programming language. | Large program code is broken down into smaller codes known as Objects and Classes in this programming language. |
| It only supports pointers. | Both pointers and references are supported. |
| Declaring variables at the beginning of a program is required. | Variables are specified anywhere in this programming language. |
| The C programming language doesn't provide exception handling. | Exception handling in Objective-C may be implemented using catch and try sections. |
| C prohibits the definition of functions with default parameters. | It permits function definitions with default parameters. |
| C cannot execute Objective-C code. | Objective-C is capable of executing C code. |
| C includes malloc(), calloc(), and free() for dynamic memory allocation and deallocation, respectively. | Objective-C includes the new and delete operators for memory allocation and deallocation. |
| Data is not protected in the C programming language. | Using the notion of encapsulation, Objective-C security is implemented. |
| There is no facility for inline function. | It supports the function inline. |
| C does not permit the overloading of functions and operators. | Objective-C enables the overloading of functions and operators. |
| It is often referred to as a function-driven language. | It is known as object-oriented programming. |
| Encapsulation, Data hiding, inheritance, polymorphism, and abstraction are not supported. | Objective-C's most essential characteristics are encapsulation, data hiding, inheritance, polymorphism, and abstraction. |
| The C language lacks support for templates. | Objective-C is compatible with templates. |
| It is beneficial for embedded services. | It is helpful for gaming, networking, etc. |

## C++ LANGUAGE AND OBJECTIVE-C

| Sr. No. | C++ | Objective-C |
| --- | --- | --- |
| 01. | C++ is a high-level, object-oriented, procedural, general-purpose programming language. It was referred to as "C with Classes". It is a C programming language extension. | Objective-C language is a general-purpose, object-oriented programming language that provides syntax and semantics for object-oriented programming and operates as a superset of the C programming language. 1980. Brad Cox and Tom Love of Productivity Products International design the product (PPI). |
| 02. | Bjarne Stroustrup created it in 1980 at Bell Laboratories. | |
| 03. | It allows for multiple inheritances. | It is not compatible with multiple inheritances. |
| 04. | Structs and classes are handled identically in C++. | Structs and classes are not handled identically in Objective-C. |
| 05. | In C++, methods are used to invoke the implemented functionality. | In Objective-C, messaging is used to invoke implemented functionality. |
| 06. | It is a typed static language. | It is a typed dynamic language. |
| 07. | True, false, and bool are used. | It employs YES, NO, and BOOL. |
| 08. | Standard Template Library is present. | It lacks template libraries. |
| 09. | Evernote, LinkedIn, Opera, Microsoft, NASA, and Facebook are among the businesses that use C++. | Uber, Pinterest, Instagram, Slack, Instacart, and more businesses use Objective-C. |
