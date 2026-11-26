```
void rodent(void) {
    char *ptr;
    squirrel_away(ptr);
    /* ptr is valid in this scope */
}
```

# 3.1.8 Risk Assessment

Referencing an object outside of its lifetime can result in an attacker being able to execute arbitrary code.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| DCL30-C | High | Probable | High | P6 | L2 |

# 3.1.9 Related Guidelines

| Guideline | Detail |
|---|---|
| CERT C Secure Coding Standard | MSC00-C. Compile cleanly at high warning levels |
| SEI CERT C++ Coding Standard | EXP54-CPP. Do not access an object outside of its lifetime |
| ISO/IEC TR 24772:2013 | Dangling References to Stack Frames [DCM] |
| ISO/IEC TS 17961 | Escaping of the address of an automatic object [address] |
| MISRA C:2012 | Rule 18.6 (required) |

# 3.1.10 Bibliography

| Reference | Detail |
|---|---|
| [Coventry 2007] | |
| [ISO/IEC 9899:2011] | 6.2.4, "Storage Durations of Objects" |