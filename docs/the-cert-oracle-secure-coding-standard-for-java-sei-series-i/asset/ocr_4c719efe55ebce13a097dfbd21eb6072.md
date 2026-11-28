access in the bytecode. Consequently, handcrafted bytecode can access these nominally private fields (see “Security Aspects in Java Bytecode Engineering” [Schönefeld 2002] for an example). Rules regarding capabilities include the following:

| Rule | Page |
| :--- | :--- |
| ERR09-J. Do not allow untrusted code to terminate the JVM | 296 |
| MET04-J. Do not increase the accessibility of overridden or hidden methods | 218 |
| OBJ08-J. Do not expose sensitive private members of an outer class from within a nested class | 192 |
| SEC00-J. Do not allow privileged blocks to leak sensitive information across a trust boundary | 570 |
| SEC04-J. Protect sensitive operations with security manager checks | 582 |
| SER08-J. Minimize privileges before deserializing from a privileged context | 558 |

# Denial of Service

Denial-of-service attacks attempt to make a computer resource unavailable or insufficiently available to its intended users. Such attacks are generally of greater concern for persistent, server-type systems than for desktop applications; nevertheless, denial-of-service issues can arise for all classes of application.

# Denial of Service through Resource Exhaustion

Denial of service can occur when resource usage is disproportionately large in comparison to the input data that causes the resource usage. Checking inputs for excessive resource consumption may be unjustified for client software that expects the user to handle resource-related problems. Even such client software, however, should check for inputs that could cause persistent denial of service, such as filling up the file system. Secure Coding Guidelines for the Java Programming Language [SCG 2009] lists some examples of possible attacks:

+   - Requesting a large image size for vector graphics, such as SVG and font files
+   - “Zip bombs,” where small files, such as ZIPs, GIFs, or gzip-encoded HTML content consume excessive resources when uncompressed because of extreme compression
+   - “Billion laughs attack,” whereby XML entity expansion causes an XML document to grow dramatically during parsing. This can be mitigated by setting the XMLConstants.FEATURE_SECURE_PROCESSING feature to enforce reasonable limits