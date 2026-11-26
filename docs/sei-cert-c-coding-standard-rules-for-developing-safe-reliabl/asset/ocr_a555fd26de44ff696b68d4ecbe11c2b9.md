```
}
/* ... More code ... */
}
```

# ## 7.5.4 Risk Assessment

Depending on the library function called, an attacker may be able to use a heap or stack overflow vulnerability to run arbitrary code.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| ARR38-C | High | Likely | Medium | P18 | L1 |

# ## 7.5.5 Related Guidelines

| C Secure Coding Standard | API00-C. Functions should validate their parameters ARR01-C. Do not apply the sizeof operator to a pointer when taking the size of an array INT30-C. Ensure that unsigned integer operations do not wrap |
|---|---|
| ISO/IEC TS 17961:2013 | Forming invalid pointers by library functions [libptr] |
| ISO/IEC TR 24772:2013 | Buffer Boundary Violation (Buffer Overflow) [HCB] Unchecked Array Copying [XYW] |
| MITRE CWE | CWE-119, Improper Restriction of Operations within the Bounds of a Memory Buffer CWE-121, Stack-based Buffer Overflow CWE-123, Write-what-where Condition CWE-125, Out-of-bounds Read CWE-805, Buffer Access with Incorrect Length Value |

# ## 7.5.6 Bibliography

| [Cassidy 2014] | Existential Type Crisis : Diagnosis of the OpenSSL Heartbleed Bug |
|---|---|
| [IETF: RFC 6520] | |
| [ISO/IEC TS 17961:2013] | |
| [VU#720951] | |