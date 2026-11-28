| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| ERR02-J | medium | likely | high | P6 | L2 |
| ERR03-J | low | probable | high | P2 | L3 |
| ERR04-J | low | probable | medium | P4 | L3 |
| ERR05-J | low | unlikely | medium | P2 | L3 |
| ERR06-J | low | unlikely | high | P1 | L3 |
| ERR07-J | low | likely | medium | P6 | L2 |
| ERR08-J | medium | likely | medium | P12 | L1 |
| ERR09-J | low | unlikely | medium | P2 | L3 |

# ERR00-J. Do not suppress or ignore checked exceptions

Programmers often suppress checked exceptions by catching exceptions with an empty or trivial catch block. Each catch block must ensure that the program continues only with valid invariants. Consequently, the catch block must either recover from the exceptional condition, rethrow the exception to allow the next nearest enclosing catch clause of a try statement to recover, or throw an exception that is appropriate to the context of the catch block.

Exceptions disrupt the expected control flow of the application. For example, no part of any expression or statement that occurs in the try block after the point from which the exception is thrown is evaluated. Consequently, exceptions must be handled appropriately. Many reasons for suppressing exceptions are invalid. For example, when the client cannot be expected to recover from the underlying problem, it is good practice to allow the exception to propagate outwards rather than to catch and suppress the exception.

# Noncompliant Code Example

This noncompliant code example simply prints the exception's stack trace.

```
try {
  //...
} catch (IOException ioe) {
  ioe.printStackTrace();
}
```