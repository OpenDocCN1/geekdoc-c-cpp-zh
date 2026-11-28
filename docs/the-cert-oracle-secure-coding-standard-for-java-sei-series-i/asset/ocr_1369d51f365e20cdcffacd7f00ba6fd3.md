A String instance differs from a String literal. The instance has a unique reference and its own intrinsic lock that is distinct from other String object instances or literals. Nevertheless, a better approach is to synchronize on a private final lock object, as shown in the following compliant solution.

# Compliant Solution (Private Final Lock Object)

This compliant solution synchronizes on a private final lock object. This is one of the few cases in which a java.lang.Object instance is useful.

```
private final Object lock = new Object();

public void doSomething() {
    synchronized (lock) {
        // ...
    }
}
```

For more information on using an Object as a lock, see rule LCK00-J.

# Risk Assessment

A significant number of concurrency vulnerabilities arise from locking on the wrong kind of object. It is important to consider the properties of the lock object rather than simply scavenging for objects on which to synchronize.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| LCK01-J | medium | probable | medium | P8 | L2 |

Automated Detection Some static analysis tools can detect violations of this rule.

# Bibliography

+   [API 2006] Class String, Collections
+   [Findbugs 2008]
+   [Miller 2009] Locking
+   [Pugh 2008] Synchronization
+   [Tutorials 2008] Wrapper Implementations