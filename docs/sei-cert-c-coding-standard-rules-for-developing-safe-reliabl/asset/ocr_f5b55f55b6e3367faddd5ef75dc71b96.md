# 10.9.8 Compliant Solution (Windows)

In this compliant solution, hFile is closed by invoking the CloseHandle() function before returning to the caller:

```
#include <Windows.h>

int func(LPCTSTR filename) {
    HANDLE hFile = CreateFile(filename, GENERIC_READ, 0, NULL,
                              OPEN_EXISTING,
                              FILE_ATTRIBUTE_NORMAL, NULL);
    if (INVALID_HANDLE_VALUE == hFile) {
        return -1;
    }
    /* ... ... */
    if (!CloseHandle(hFile)) {
        return -1;
    }

    return 0;
}
```

# 10.9.9 Risk Assessment

Failing to properly close files may allow an attacker to exhaust system resources and can increase the risk that data written into in-memory file buffers will not be flushed in the event of abnormal program termination.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| FIO42-C | Medium | Unlikely | Medium | P4 | L3 |

# 10.9.10 Related Guidelines

| Guideline | Description |
|---|---|
| SEI CERT C++ Coding Standard | FIO51-CPP. Close files when they are no longer needed |
| CERT Oracle Secure Coding Standard for Java | FIO04-J. Release resources when they are no longer needed |
| ISO/IEC TS 17961:2013 | Failing to close files or free dynamic memory when they are no longer needed [fileclose] |
| MITRE CWE | CWE-404, Improper Resource Shutdown or Release |

# 10.9.11 Bibliography

| Reference | Details |
|---|---|
| [IEEE Std 1003.1:2013] | XSH, System Interfaces, open |