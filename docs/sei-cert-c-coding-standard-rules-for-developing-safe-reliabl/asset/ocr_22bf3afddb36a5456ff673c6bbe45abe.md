# 7.2.5 Risk Assessment

Failure to properly specify the size of a variable length array may allow arbitrary code execution or result in stack exhaustion.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ARR32-C | High | Probable | High | P6 | L2 |

# 7.2.6 Related Guidelines

| | |
| :--- | :--- |
| CERT C Secure Coding Standard | INT01-C. Use size_t or ssize_t for all integer values representing the size of an object |
| ISO/IEC TR 24772:2013 | Unchecked Array Indexing [XYZ] |
| ISO/IEC TS 17961:2013 | Tainted, potentially mutilated, or out-of-domain integer values are used in a restricted sink [taintsink] |

# 7.2.7 Bibliography

+   [Griffiths 2006]