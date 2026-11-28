Compliant solutions must ensure that security exceptions such as `java.security.AccessControlException` and `java.lang.SecurityException` continue to be logged and sanitized appropriately. See rule ERR02-J for additional information. The MyException-Reporter class from rule ERR00-J demonstrates an acceptable approach for this logging and sanitization.

For scalability, the switch statement should be replaced with some sort of mapping from integers to valid file names or at least an enum type representing valid files.

# Risk Assessment

Exceptions may inadvertently reveal sensitive information unless care is taken to limit the information disclosure.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| ERR01-J | medium | probable | high | P4 | L3 |

# Related Vulnerabilities

CVE-2009-2897 describes several cross-site scripting (XSS) vulnerabilities in several versions of SpringSource Hyperic HQ. These vulnerabilities allow remote attackers to inject arbitrary web script or HTML via invalid values for numerical parameters. They are demonstrated by an uncaught `java.lang.NumberFormatException` exception resulting from entering several invalid numeric parameters to the web interface.

# Related Guidelines

+   - C++ Secure Coding Standard: ERR12-CPP. Do not allow exceptions to transmit sensitive information
+   - MITRE CWE: CWE-209. Information exposure through an error message
+   - MITRE CWE: CWE-600. Uncaught exception in servlet
+   - MITRE CWE: CWE-497. Exposure of system data to an unauthorized control sphere

# Bibliography

+   - [Gong 2003] 9.1, Security Exceptions

# ERR02-J. Prevent exceptions while logging data

Exceptions that are thrown while logging is in progress can prevent successful logging unless special care is taken. Failure to account for exceptions during the logging process can cause security vulnerabilities, such as allowing an attacker to conceal critical security