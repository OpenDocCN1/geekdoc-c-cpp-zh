```
} catch (InterruptedException e) {
    Thread.currentThread().interrupt(); // Reset interrupted status
} catch (ExecutionException e) {
    Throwable exception = e.getCause();
    // Forward to exception reporter
}
}
```

Furthermore, any exception that prevents doSomething() from obtaining the Future value can be handled as required.

# Exceptions

TPS03-EX0: This rule may be violated only when the code for all runnable and callable tasks has been audited to ensure that exceptional conditions are impossible. Nonetheless, it remains good practice to install a task-specific or global exception handler to initiate recovery or log any exceptional conditions.

# Risk Assessment

Failure to provide a mechanism for reporting that tasks in a thread pool failed as a result of an exceptional condition can make it difficult or impossible to diagnose the problem.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| TPS03-J | low | probable | medium | P4 | L3 |

# Related Guidelines

MITRE CWE CWE-392. Missing report of error condition

# Bibliography

+   [API 2006] Interfaces ExecutorService, ThreadFactory; class Thread
+   [Goetz 2006a] Chapter 7.3, Handling Abnormal Thread Termination