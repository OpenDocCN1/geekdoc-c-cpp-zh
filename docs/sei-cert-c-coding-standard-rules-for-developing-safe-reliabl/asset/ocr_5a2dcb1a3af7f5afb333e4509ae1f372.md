```
/* ... */
}
```

# 10.13.3 Risk Assessment

Incorrectly specified format strings can result in memory corruption or abnormal program termination.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FIO47-C | High | Unlikely | Medium | P6 | L2 |

# 10.13.4 Related Guidelines

| SEI CERT C++ Coding Standard | FIO00-CPP. Take care when creating format strings |
| :--- | :--- |
| ISO/IEC TS 17961:2013 | Using invalid format strings [invfmtstr] |
| MITRE CWE | CWE-686, Function Call with Incorrect Argument Type |

# 10.13.5 Bibliography

| [ISO/IEC 9899:2011] | Subclause 7.21.6.1, “The fprintf Function” |
| :--- | :--- |