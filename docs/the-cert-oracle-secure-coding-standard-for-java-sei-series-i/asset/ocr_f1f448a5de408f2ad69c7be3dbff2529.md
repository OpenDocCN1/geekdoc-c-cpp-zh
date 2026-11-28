```
fin[0] = new FileInputStream(password_file);
  } catch (FileNotFoundException x) {
    } // report to handler
  }
  return null;
}});
return fin[0];
}
}
```

# Risk Assessment

Returning references to sensitive resources from within a doPrivileged() block can break encapsulation and confinement and leak capabilities. Any caller who can invoke the privileged code directly and obtain a reference to a sensitive resource or field can maliciously modify its elements.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| SEC00-J | medium | likely | high | P6 | L2 |

# Automated Detection

Identifying sensitive information requires assistance from the programmer; fully automated identification of sensitive information is beyond the current state of the art.

Assuming user-provided tagging of sensitive information, escape analysis could be performed on the doPrivileged() blocks to prove that nothing sensitive leaks out from them. Methods similar to those used in thread-role analysis could be used to identify the methods that must, or must not, be called from doPrivileged() blocks.

# Related Guidelines

| MITRE CWE | CWE-266. Incorrect privilege assignment |
| | CWE-272. Least privilege violation |
| Secure Coding Guidelines for the Java Programming Language, Version 3.0 | Guideline 6-2. Safely invoke java.security.AccessController.doPrivileged() |

# Bibliography

+   - [API 2006] Method doPrivileged()
+   - [Gong 2003] Sections 6.4, AccessController, and 9.5, Privileged Code