In this case, the method synchronization uses the intrinsic lock associated with each instance of the class rather than the intrinsic lock associated with the class itself. Consequently, threads constructed using different Runnable instances may observe inconsistent values of counter.

# Compliant Solution (Static Lock Object)

This compliant solution ensures the atomicity of the increment operation by locking on a static object.

```
public class CountBoxes implements Runnable {
    private static int counter;
    // ...
    private static final Object lock = new Object();

    public void run() {
        synchronized (lock) {
            counter++;
            // ...
        }
    }
    // ...
}
```

It is unnecessary to declare the counter variable volatile when using synchronization.

# Risk Assessment

Using an instance lock to protect static shared data can result in nondeterministic behavior.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| LCK06-J | medium | probable | medium | P8 | L2 |

Automated Detection Some static analysis tools can detect violations of this rule.

# Related Guidelines

MITRE CWE CWE-667, Improper Locking

# Bibliography

[API 2006]