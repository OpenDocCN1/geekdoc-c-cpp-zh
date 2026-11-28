
## Noncompliant Code Example (Generic Exception)

An unchecked cast of a generic type with parameterized exception declaration can also result in unexpected checked exceptions. All such casts are diagnosed by the compiler unless the warnings are suppressed.

```java
interface Thr<EXC extends Exception> {
    void fn() throws EXC;
}

public class UndeclaredGen {
    static void undeclaredThrow() throws RuntimeException {
        @SuppressWarnings("unchecked") // Suppresses warnings
        Thr<RuntimeException> thr = (Thr<RuntimeException>)(Thr)
            new Thr<IOException>() {
                public void fn() throws IOException {
                    throw new IOException();
                }
            };
        thr.fn();
    }

    public static void main(String[] args) {
        undeclaredThrow();
    }
}
```

## Noncompliant Code Example (Thread.stop(Throwable))

According to the Java API [API 2006], class Thread:

[Thread.stop()] may be used to generate exceptions that its target thread is unprepared to handle (including checked exceptions that the thread could not possibly throw, were it not for this method). For example, the following method is behaviorally identical to Java's throw operation but circumvents the compiler's attempts to guarantee that the calling method has declared all of the checked exceptions that it may throw:

```java
static void sneakyThrow(Throwable t) {
    Thread.currentThread().stop(t);
}
```

Note that both versions of Thread.stop() are deprecated, so this code also violates rule MET02-J.

## Noncompliant Code Example (Bytecode Manipulation)

It is also possible to disassemble a class, remove any declared checked exceptions, and reassemble the class so that checked exceptions are thrown at runtime when the class is used [Roubtsov 2003a]. Compiling against a class that declares the checked exception and supplying at runtime a class that lacks the declaration can also result in undeclared checked exceptions. Undeclared checked exceptions can also be produced through crafted use of the sun.corba.Bridge class. All these practices are violations of this rule.

## Risk Assessment

Failure to document undeclared checked exceptions can result in checked exceptions that the caller is unprepared to handle, consequently violating the safety property.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| ERR06-J | low | unlikely | high | P1 | L3 |

## Related Guidelines

- MITRE CWE CWE-703. Improper check or handling of exceptional conditions CWE-248. Uncaught exception

## Bibliography

- [Bloch 2008] Item 2. Consider a builder when faced with many constructor parameters
- [Goetz 2004b]
- [JLS 2005] Chapter 11, Exceptions
- [Roubtsov 2003a]
- [Schwarz 2004]
- [Venners 2003] Scalability of Checked Exceptions

## ERR07-J. Do not throw RuntimeException, Exception, or Throwable

Methods must not throw RuntimeException, Exception, or Throwable. Handling these exceptions requires catching RuntimeException, which is disallowed by rule ERR08-J. Moreover, throwing a RuntimeException can lead to subtle errors; for example, a caller cannot examine the exception to determine why it was thrown and consequently cannot attempt recovery.

Methods can throw a specific exception subclassed from Exception or RuntimeException. Note that it is permissible to construct an exception class specifically for a single throw statement.

## Noncompliant Code Example

The isCapitalized() method in this noncompliant code example accepts a string and returns true when the string consists of a capital letter followed by lowercase letters. The method also throws a RuntimeException when passed a null string argument.

```java
boolean isCapitalized(String s) {
if (s == null) {
throw new RuntimeException("Null String");
}
if (s.equals("")) {
return true;
}
String first = s.substring(0, 1);
String rest = s.substring(1);
return (first.equals(first.toUpperCase()) &&
rest.equals(rest.toLowerCase()));
}
```

A calling method must also violate rule ERR08-J to determine whether the RuntimeException was thrown.

## Compliant Solution

This compliant solution throws NullPointerException to denote the specific exceptional condition.

```java
boolean isCapitalized(String s) {
if (s == null) {
throw new NullPointerException();
}
if (s.equals("")) {
return true;
}
String first = s.substring(0, 1);
String rest = s.substring(1);
return (first.equals(first.toUpperCase()) &&
rest.equals(rest.toLowerCase()));
}
```

Note that the null check is redundant; if it were removed, the subsequent call to s.equals("") would throw a NullPointerException when s is null. However, the null check explicitly indicates the programmer's intent. More complex code may require explicit testing of invariants and appropriate throw statements.

## Noncompliant Code Example

This noncompliant code example specifies the Exception class in the throws clause of the method declaration for the doSomething() method.

```java
private void doSomething() throws Exception {
//...
}
```

## Compliant Solution

This compliant solution declares a more specific exception class in the throws clause of the method declaration for the doSomething() method.

```java
private void doSomething() throws IOException {
//...
}
```

## Exceptions

ERR07-J-EX0: Classes that sanitize exceptions to comply with a security policy are permitted to translate specific exceptions into more general exceptions. This translation could potentially result in throwing RuntimeException, Exception, or Throwable in some cases, depending on the requirements of the security policy.

## Risk Assessment

Throwing RuntimeException, Exception, or Throwable prevents classes from catching the intended exceptions without catching other unintended exceptions as well.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ERR07-J | low | likely | medium | P6 | L2 |

## Related Guidelines

- MITRE CWE CWE-397. Declaration of throws for generic exception

## Bibliography

- [Goetz 2004b]
- [Tutorials 2008] Unchecked Exceptions—The Controversy

## ERR08-J. Do not catch NullPointerException or any of its ancestors

Programs must not catch java.lang.NullPointerException. A NullPointerException exception thrown at runtime indicates the existence of an underlying null pointer dereference that must be fixed in the application code (see rule EXP01-J for more information). Handling the underlying null pointer dereference by catching the NullPointerException rather than fixing the underlying problem is inappropriate for several reasons. First, catching NullPointerException adds significantly more performance overhead than simply adding the necessary null checks [Bloch 2008]. Second, when multiple expressions in a try block are capable of throwing a NullPointerException, it is difficult or impossible to determine which expression is responsible for the exception because the NullPointerException catch block handles any NullPointerException thrown from any location in the try block. Third, programs rarely remain in an expected and usable state after a NullPointerException has been thrown. Attempts to continue execution after first catching and logging (or worse, suppressing) the exception rarely succeed.

Likewise, programs must not catch RuntimeException, Exception, or Throwable. Few, if any, methods are capable of handling all possible runtime exceptions. When a method catches RuntimeException, it may receive exceptions unanticipated by the designer, including NullPointerException and ArrayIndexOutOfBoundsException. Many catch clauses simply log or ignore the enclosed exceptional condition and attempt to resume normal execution; this practice often violates rule ERR00-J. Runtime exceptions often indicate bugs in the program that should be fixed by the developer and often cause control flow vulnerabilities.

## Noncompliant Code Example (NullPointerException)

This noncompliant code example defines an isName() method that takes a String argument and returns true if the given string is a valid name. A valid name is defined as two capitalized words separated by one or more spaces. Rather than checking to see whether the given string is null, the method catches NullPointerException and returns false.
