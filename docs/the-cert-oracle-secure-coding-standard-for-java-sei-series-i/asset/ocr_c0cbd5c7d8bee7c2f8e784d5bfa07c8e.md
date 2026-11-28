| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| IDS06-J | medium | unlikely | medium | P4 | L3 |

**Automated Detection** Static analysis tools that perform taint analysis can diagnose some violations of this rule.

+   - **CERT C Secure Coding Standard** FIO30-C. Exclude user input from format strings
+   - **CERT C++ Secure Coding Standard** FIO30-CPP Exclude user input from format strings
+   - **ISO/IEC TR 24772:2010** Injection [RST]
+   - **MITRE CWE** CWE-134. Uncontrolled format string

+   - **[API 2006]** Class Formatter
+   - **[Seacord 2005]** Chapter 6, Formatted Output

# ## IDS07-J. Do not pass untrusted, unsanitized data to the Runtime.exec() method

External programs are commonly invoked to perform a function required by the overall system. This is a form of reuse and might even be considered a crude form of component-based software engineering. Command and argument injection vulnerabilities occur when an application fails to sanitize untrusted input and uses it in the execution of external programs.

Every Java application has a single instance of class Runtime that allows the application to interface with the environment in which the application is running. The current runtime can be obtained from the Runtime.getRuntime() method. The semantics of Runtime.exec() are poorly defined, so it’s best not to rely on its behavior any more than necessary, but typically it invokes the command directly without a shell. If you want a shell, you can use /bin/sh -c on POSIX or cmd.exe on Windows. The variants of exec() that take the command line as a single string split it using a StringTokenizer. On Windows, these tokens are concatenated back into a single argument string before being executed.

Consequently, command injection attacks cannot succeed unless a command interpreter is explicitly invoked. However, argument injection attacks can occur when arguments have spaces, double quotes, and so forth, or start with a - or / to indicate a switch.