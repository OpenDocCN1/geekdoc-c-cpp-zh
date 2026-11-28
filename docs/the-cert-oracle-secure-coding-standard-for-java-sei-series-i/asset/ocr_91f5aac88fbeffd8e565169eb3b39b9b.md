For noncritical cases, such as adding some randomness to a game or unit testing, the use of class Random is acceptable. However, it is worth reiterating that the resulting low-entropy random numbers are insufficiently random to be used for security-critical applications, such as cryptography.

MSC02-EX1: Predictable sequences of pseudorandom numbers are required in some cases, such as when running regression tests of program behavior. Use of the insecure java.util.Random class is permitted in such cases. However, security-related applications may invoke this exception only for testing purposes; this exception may not be applied in a production context.

# Risk Assessment

Predictable random number sequences can weaken the security of critical applications such as cryptography.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| MSC02-J | high | probable | medium | P12 | L1 |

# Related Vulnerabilities

+   - CVE-2006-6969

# Related Guidelines

+   - CERT C Secure Coding Standard: MSC30-C. Do not use the rand() function for generating pseudorandom numbers
+   - CERT C++ Secure Coding Standard: MSC30-CPP. Do not use the rand() function for generating pseudorandom numbers
+   - MITRE CWE: CWE-327, Use of a broken or risky cryptographic algorithm
+   - MITRE CWE: CWE-330, Use of insufficiently random values
+   - MITRE CWE: CWE-332, Insufficient entropy in PRNG
+   - MITRE CWE: CWE-336, Same seed in PRNG
+   - MITRE CWE: CWE-337, Predictable seed in PRNG

# Bibliography

+   - [API 2006] Class Random
+   - [API 2006] Class SecureRandom
+   - [Find Bugs 2008] BC. Random objects created and used only once
+   - [Monsch 2006]