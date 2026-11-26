```
fd = open(ms, O_CREAT | O_EXCL | O_WRONLY | O_TRUNC, perms);
if (fd == -1) {
    /* Handle error */
}
}
```

# 4.7.10 Risk Assessment

Calling a function with incorrect arguments can result in unexpected or unintended program behavior.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| EXP37-C | Medium | Probable | High | P4 | L3 |

# 4.7.11 Related Guidelines

| CERT C Secure Coding Standard | DCL07-C. Include the appropriate type information in function declarators MSC00-C. Compile cleanly at high warning levels FIO06-C. Create files with appropriate access permissions |
| ISO/IEC TR 24772:2013 | Subprogram Signature Mismatch [OTR] |
| ISO/IEC TS 17961 | Calling functions with incorrect arguments [argcomp] |
| MISRA C:2012 | Rule 8.2 (required) Rule 17.3 (mandatory) |
| MITRE CWE | CWE-628, Function Call with Incorrectly Specified Arguments CWE-686, Function Call with Incorrect Argument Type |

# 4.7.12 Bibliography

| [CVE] | CVE-2006-1174 |
| [ISO/IEC 9899:2011] | 6.3.2.3, “Pointers” 6.5.2.2, “Function Calls” |
| [IEEE Std 1003.1:2013] | open() |
| [Spinellis 2006] | Section 2.6.1, “Incorrect Routine or Arguments” |