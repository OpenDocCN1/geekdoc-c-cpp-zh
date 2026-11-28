
## Chapter 16 Platform Security (SEC) 569

- Rules 569
- Risk Assessment Summary 570
- SEC00-J. Do not allow privileged blocks to leak sensitive information across a trust boundary 570
- SEC01-J. Do not allow tainted variables in privileged blocks 574
- SEC02-J. Do not base security checks on untrusted sources 577
- SEC03-J. Do not load trusted classes after allowing untrusted code to load arbitrary classes 579
- SEC04-J. Protect sensitive operations with security manager checks 582
- SEC05-J. Do not use reflection to increase accessibility of classes, methods, or fields 585
- SEC06-J. Do not rely on the default automatic signature verification provided by URLClassLoader and java.util.jar 592
- SEC07-J. Call the superclass getPermissions() method when writing a custom class loader 597
- SEC08-J. Define wrappers around native methods 599

## Chapter 17 Runtime Environment (ENV) 603

Rules 603

Risk Assessment Summary 603

- ENV00-J. Do not sign code that performs only unprivileged operations 604
- ENV01-J. Place all security-sensitive code in a single jar and sign and seal it 606
- ENV02-J. Do not trust the values of environment variables 610
- ENV03-J. Do not grant dangerous combinations of permissions 613
- ENV04-J. Do not disable bytecode verification 617
- ENV05-J. Do not deploy an application that can be remotely monitored 618

## Chapter 18 Miscellaneous (MSC) 625

Rules 625

Risk Assessment Summary 625

- MSC00-J. Use SSLSocket rather than Socket for secure data exchange 626
- MSC01-J. Do not use an empty infinite loop 630
- MSC02-J. Generate strong random numbers 632
- MSC03-J. Never hard code sensitive information 635
- MSC04-J. Do not leak memory 638
- MSC05-J. Do not exhaust heap space 647
- MSC06-J. Do not modify the underlying collection when an iteration is in progress 653
- MSC07-J. Prevent multiple instantiations of singleton objects 657

## Glossary 669

## References 677

## Index 693

This page intentionally left blank

## Foreword

*James Gosling*

Security in computer systems has been a serious issue for decades. This past decade’s explosion in the dependence on networks and the computers connected to them has raised the issue to stratospheric levels. When Java was first designed, dealing with security was a key component. And in the years since then, all of the various standard libraries, frameworks, and containers that have been built have had to deal with security too. In the Java world, security is not viewed as an add-on feature. It is a pervasive way of thinking. Those who forget to think in a secure mindset end up in trouble.

But just because the facilities are there doesn’t mean that security is assured automatically. A set of standard practices has evolved over the years. The CERT® Oracle® Secure Coding Standard for Java™ is a compendium of these practices. These are not theoretical research papers or product marketing blurbs. This is all serious, mission-critical, battle-tested, enterprise-scale stuff.

This page intentionally left blank

## Preface

An essential element of secure coding in the Java programming language is a well-documented and enforceable coding standard. The CERT Oracle Secure Coding Standard for Java provides rules for secure coding in the Java programming language. The goal of these rules is to eliminate insecure coding practices that can lead to exploitable vulnerabilities. The application of the secure coding standard leads to higher quality systems that are safe, secure, reliable, dependable, robust, resilient, available, and maintainable and can be used as a metric to evaluate source code for these properties (using manual or automated processes).

This coding standard affects a wide range of software systems developed in the Java programming language.

### Scope

The CERT Oracle Secure Coding Standard for Java focuses on the Java Standard Edition 6 Platform (Java SE 6) environment and includes rules for secure coding using the Java programming language and libraries. The Java Language Specification, 3rd edition [JLS 2005] prescribes the behavior of the Java programming language and served as the primary reference for the development of this standard. This coding standard also addresses new features of the Java SE 7 Platform. Primarily, these features provide alternative compliant solutions to secure coding problems that exist in both the Java SE 6 and Java SE 7 platforms.

Languages such as C and C++ allow undefined, unspecified, or implementation-defined behaviors, which can lead to vulnerabilities when a programmer makes incorrect assumptions about the underlying behavior of an API or language construct. The Java Language Specification goes further to standardize language requirements because Java is designed to be a “write once, run anywhere” language. Even then, certain behaviors are left to the discretion of the implementor of the Java Virtual Machine (JVM) or the Java compiler. This standard identifies such language peculiarities and demonstrates secure coding practices to avoid them.

Focusing only on language issues does not translate to writing secure software. Design flaws in Java application programming interfaces (APIs) sometimes lead to their deprecation. At other times, the APIs or the relevant documentation may be interpreted incorrectly by the programming community. This standard identifies such problematic APIs and highlights their correct use. Examples of commonly used faulty design patterns (anti-patterns) and idioms are also included.

The Java language, its core and extension APIs, and the JVM provide security features such as the security manager, access controller, cryptography, automatic memory management, strong type checking, and bytecode verification. These features provide sufficient security for most applications, but their proper use is of paramount importance. This standard highlights the pitfalls and caveats associated with the security architecture and stresses its correct implementation. Adherence to this standard safeguards the confidentiality, integrity, and availability (CIA) of trusted programs and helps eliminate exploitable security flaws that can result in denial-of-service attacks, time-of-check-to-time-of-use attacks, information leaks, erroneous computations, and privilege escalation.

Software that complies with this standard provides its users the ability to define fine-grained security policies and safely execute trusted mobile code on untrusted systems or untrusted mobile code on trusted systems.

### Included Libraries

This secure coding standard addresses security issues primarily applicable to the lang and util libraries, as well as to the Collections, Concurrency Utilities, Logging, Management, Reflection, Regular Expressions, Zip, I/O, JMX, JNI, Math, Serialization, and XML JAXP libraries. This standard avoids the inclusion of open bugs that have already been fixed or those that lack security ramifications. A functional bug is included only when it is likely that it occurs with high frequency, causes considerable security concerns, or affects most Java technologies that rely on the core platform. This standard is not limited to security issues specific to the Core API but also includes important security concerns pertaining to the standard extension APIs (javax package).
