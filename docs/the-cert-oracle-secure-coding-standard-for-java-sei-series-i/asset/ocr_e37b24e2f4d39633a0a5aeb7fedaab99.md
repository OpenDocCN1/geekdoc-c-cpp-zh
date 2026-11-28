# # Risk Assessment

Ignoring or suppressing exceptions can result in inconsistent program state.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ERR00-J | low | probable | medium | P4 | L3 |

# ## Automated Detection

Detection of suppressed exceptions is straightforward. Sound determination of which specific cases represent violations of this rule and which represent permitted exceptions to the rule is infeasible. Heuristic approaches may be effective.

# ## Related Vulnerabilities

AMQ-1272 describes a vulnerability in the ActiveMQ service. When ActiveMQ receives an invalid username and password from a Stomp client, a security exception is generated but is subsequently ignored, leaving the client connected with full and unrestricted access to ActiveMQ.

# ## Related Guidelines

+   - MITRE CWE CWE-390. Detection of error condition without action

# ## Bibliography

+   - [Bloch 2008] Item 65. Don't ignore exceptions; Item 62. Document all exceptions thrown by each method

+   - [Goetz 2006a] 5.4, Blocking and Interruptible Methods

+   - [JLS 2005] Chapter 11, Exceptions

# ## ERR01-J. Do not allow exceptions to expose sensitive information

Failure to filter sensitive information when propagating exceptions often results in information leaks that can assist an attacker's efforts to develop further exploits. An attacker may craft input arguments to expose internal structures and mechanisms of the application. Both the exception message text and the type of an exception can leak information. For example, the FileNotFoundException message reveals information about the file system layout, and the exception type reveals the absence of the requested file.

This rule applies to server-side applications as well as to clients. Attackers can glean sensitive information not only from vulnerable web servers but also from victims who use vulnerable web browsers. In 2004, Schönefeld discovered an exploit for the Opera v7.54

+   1. https://issues.apache.org/jira/browse/AMQ-1272