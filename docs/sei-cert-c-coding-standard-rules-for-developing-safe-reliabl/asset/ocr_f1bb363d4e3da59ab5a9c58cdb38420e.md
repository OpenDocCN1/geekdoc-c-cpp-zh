> This restriction does not apply to POSIX applications, as POSIX.1-2008 requires raise() to be async-signal-safe.

See also undefined behavior 131.

# 12.1.7.2 OpenBSD

The OpenBSD signal() manual page lists a few additional functions that are asynchronous-safe in OpenBSD but “probably not on other systems” [OpenBSD], including snprintf(), vsnprintf(), and syslog_r() but only when the syslog_data struct is initialized as a local variable.

# 12.1.8 Risk Assessment

Invoking functions that are not asynchronous-safe from within a signal handler is undefined behavior.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SIG30-C | High | Likely | Medium | P18 | L1 |

# 12.1.8.1 Related Vulnerabilities

For an overview of software vulnerabilities resulting from improper signal handling, see Michal Zalewski’s paper “Delivering Signals for Fun and Profit” [Zalewski 2001].

CERT Vulnerability Note VU #834865, “Sendmail signal I/O race condition,” describes a vulnerability resulting from a violation of this rule. Another notable case where using the longjmp() function in a signal handler caused a serious vulnerability is wu-ftpd 2.4 [Greenman 1997]. The effective user ID is set to 0 in one signal handler. If a second signal interrupts the first, a call is made to longjmp(), returning the program to the main thread but without lowering the user’s privileges. These escalated privileges can be used for further exploitation.

# 12.1.9 Related Guidelines

| ISO/IEC TS 17961:2013 | Calling functions in the C Standard Library other than abort(), _Exit(), and signal() from within a signal handler [asyncsig] |
| :--- | :--- |
| MITRE CWE | CWE-479, Signal Handler Use of a Non-reentrant Function |

# 12.1.10 Bibliography

| [C99 Rationale 2003] | Subclause 5.2.3, “Signals and Interrupts” Subclause 7.14.1.1, “The signal Function” |
| :--- | :--- |
| [Dowd 2006] | Chapter 13, “Synchronization and State” |
| [Greenman 1997] | |