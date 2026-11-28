# Related Guidelines

| CERT C Secure Coding Standard | EXP30-C. Do not depend on order of evaluation between sequence points |
| CERT C++ Secure Coding Standard | EXP30-CPP. Do not depend on order of evaluation between sequence points |
| ISO/IEC TR 24772:2010 | Side Effects and Order of Evaluation [SAM] |

# Bibliography

[JLS 2005] §15.7, Evaluation Order
§15.7.3, Evaluation Respects Parentheses and Precedence

# EXP06-J. Do not use side-effecting expressions in assertions

The assert statement is a convenient mechanism for incorporating diagnostic tests in code. Expressions used with the standard assert statement must avoid side effects. Typically, the behavior of the assert statement depends on the status of a runtime property. When enabled, the assert statement is designed to evaluate its expression argument and throw an AssertionError if the result of the expression is false. When disabled, assert is defined to be a no-op; any side effects resulting from evaluation of the expression in the assertion are lost when assertions are disabled. Consequently, programs must not use side-effecting expressions in assertions.

# Noncompliant Code Example

This noncompliant code is attempting to delete all the null names from the list in an assertion. However, the boolean expression is not evaluated when assertions are disabled.

```
private ArrayList<String> names;

void process(int index) {
    assert names.remove(null); // side-effect
    // ...
}
```

# Compliant Solution

Avoid the possibility of side effects in assertions. This can be achieved by decoupling the boolean expression from the assertion.