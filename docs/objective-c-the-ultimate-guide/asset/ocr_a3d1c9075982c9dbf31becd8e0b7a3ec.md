- D_FORTIFY_SOURCE: It adds static and dynamic bounds checking to a number of routines that would otherwise have none (sprintf, vsprintf, snprintf, vsnprintf, memcpy, memcmp, memmove, memset, strcpy, stpcpy, strncpy, strcat and strncat). Only compile-time inspection is performed if the level is set to 1 (-D_FORTIFY_SOURCE=1). When building for macOS 10.6 and later, Level 1 is enabled by default. Level 2 includes extra run-time verification.

- MallocCorruptionAbort: An environment variable that instructs 32-bit Apps to abort malloc calls if the heap structure is corrupted. Aborting on heap corruption is enabled by default in 64-bit Apps.

+   - Control flow expressions like “if,” “for,” “while,” “switch,” and “try” should not be too nested.

+   - In the case of an exception, implement an appropriate error-handling mechanism:

```
void save() {
    try {
        saveDocument();
    } catch (const std::exception& ex) {
        log << "Exception while saving document: "
        << ex.what() ;
    }
}
```

+   - Tampering with the Code: The Mobile Security Testing Guide describes the following factors that might make debugging an application difficult:
+   ptrace: This is the most popular system call used by Apps to observe and manipulate other processes.

+   - Excessive functionality: Remove any secret backdoor functionality or other internal development security controls that are not meant to be released into production.

Check all security protections are turned on in the production environment.