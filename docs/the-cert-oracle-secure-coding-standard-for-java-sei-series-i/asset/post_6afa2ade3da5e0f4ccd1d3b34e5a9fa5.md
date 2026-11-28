
## Compliant Solution

This compliant solution explicitly checks the String argument for null rather than catching NullPointerException.

```java
boolean isName(String s) {
if (s == null) {
return false;
}
String names[] = s.split(" ");
if (names.length != 2) {
return false;
}
return (isCapitalized(names[0]) && isCapitalized(names[1]));
}
```

## Compliant Solution

This compliant solution omits an explicit check for a null reference and permits a NullPointerException to be thrown.

```java
boolean isName(String s) /* throws NullPointerException */ {
String names[] = s.split(" ");
if (names.length != 2) {
return false;
}
return (isCapitalized(names[0]) && isCapitalized(names[1]));
}
```

Omitting the null check means that the program fails more quickly than if the program had returned false and lets an invoking method discover the null value. A method that throws a NullPointerException without a null check must provide a precondition that the argument being passed to it is not null.

## Noncompliant Code Example (Explicit Null Checks)

This noncompliant code example is derived from the logging service null object design pattern described by Henney [Henney 2003]. The logging service is composed of two classes: one that prints the triggering activity's details to a disk file using the FileLog class and another that prints to the console using the ConsoleLog class. An interface, Log, defines a write() method that is implemented by the respective log classes. Method selection occurs polymorphically at runtime. The logging infrastructure is subsequently used by a Service class.

```java
public interface Log {
void write(String messageToLog);
}

public class FileLog implements Log {
private final FileWriter out;

FileLog(String logFileName) throws IOException {
out = new FileWriter(logFileName, true);
}

public void write(String messageToLog) {
// write message to file
}
}

public class ConsoleLog implements Log {
public void write(String messageToLog) {
System.out.println(messageToLog); // write message to console
}
}

class Service {
private Log log;

Service() {
this.log = null; // no logger
}

Service(Log log) {
this.log = log; // set the specified logger
}
}
```

```java
public void handle() {
try {
log.write("Request received and handled");
} catch (NullPointerException npe) {
// Ignore
}
}

public static void main(String[] args) throws IOException {
Service s = new Service(new FileLog("logfile.log"));
s.handle();

s = new Service(new ConsoleLog());
s.handle();
}
```

Each Service object must support the possibility that a Log object may be null because clients may choose not to perform logging. This noncompliant code example eliminates null checks using a try-catch block that ignores NullPointerException.

This design choice suppresses genuine occurrences of NullPointerException in violation of rule ERR00-J. It also violates the design principle that exceptions should be used only for exceptional conditions because ignoring a null Log object is part of the ordinary operation of a server.

## Compliant Solution (Null Object Pattern)

The null object design pattern provides an alternative to the use of explicit null checks in code. It reduces the need for explicit null checks through the use of an explicit, safe null object rather than a null reference.

This compliant solution modifies the no-argument constructor of class Service to use the do nothing behavior provided by an additional class, Log.NULL; it leaves the other classes unchanged.

```java
public interface Log {
public static final Log NULL = new Log() {
public void write(String messageToLog) {
// do nothing
}
};
void write(String messageToLog);
}

class Service {
private final Log log = Log.NULL;
// ...
}
```

Declaring the log reference final ensures that its value is assigned during initialization. An acceptable alternative implementation uses accessor methods to control all interaction with the reference to the current log. The accessor method to set a log ensures use of the null object in place of a null reference. The accessor method to get a log ensures that any retrieved instance is either an actual logger or a null object (but never a null reference). Instances of the null object are immutable and are inherently thread-safe.

Some system designs require returning a value from a method rather than implementing do-nothing behavior. One acceptable approach is use of an exceptional value object that throws an exception before the method returns [Cunningham 1995]. This can be a useful alternative to returning null.

In distributed environments, the null object must be passed by copy to ensure that remote systems avoid the overhead of a remote call argument evaluation on every access to the null object. Null object code for distributed environments must also implement the Serializable interface.

Code that uses this pattern must be clearly documented to ensure that security-critical messages are never discarded because the pattern has been misapplied.

## Noncompliant Code Example (Division)

This noncompliant code example assumes that the original version of the division() method was declared to throw only ArithmeticException. However, the caller catches the more general Exception type to report arithmetic problems rather than catching the specific ArithmeticException type. This practice is risky because future changes to the method signature could add to the more exceptions list of potential exceptions the caller must handle. In this example, a revision of the division() method can throw IOException in addition to ArithmeticException. However, the compiler cannot diagnose the lack of a corresponding handler because the invoking method already catches IOException as a result of catching Exception. Consequently, the recovery process might be inappropriate for the specific exception type that is thrown. Furthermore, the developer has failed to anticipate that catching Exception also catches unchecked exceptions.

```java
public class DivideException {
  public static void division(int totalSum, int totalNumber)
      throws ArithmeticException, IOException {
    int average = totalSum / totalNumber;
    // Additional operations that may throw IOException...
    System.out.println("Average: " + average);
  }
}

public static void main(String[] args) {
  try {
    division(200, 5);
    division(200, 0); // Divide by zero
  } catch (Exception e) {
    System.out.println("Divide by zero exception : "
        + e.getMessage());
  }
}
```

## Noncompliant Code Example

This noncompliant code example attempts to solve the problem by specifically catching ArithmeticException. However, it continues to catch Exception and consequently catches both unanticipated checked exceptions and unanticipated runtime exceptions.

```java
try {
  division(200, 5);
  division(200, 0); // Divide by zero
} catch (ArithmeticException ae) {
  throw new DivideByZeroException();
} catch (Exception e) {
  System.out.println("Exception occurred : " + e.getMessage());
}
```

Note that DivideByZeroException is a custom exception type that extends Exception.

## Compliant Solution

This compliant solution catches only the specific anticipated exceptions (ArithmeticException and IOException). All other exceptions are permitted to propagate up the call stack.

```java
import java.io.IOException;

public class DivideException {
    public static void main(String[] args) {
        try {
            division(200, 5);
            division(200, 0); // Divide by zero
        } catch (ArithmeticException ae) {
            // DivideByZeroException extends Exception so is checked
            throw new DivideByZeroException();
        } catch (IOException ex) {
            ExceptionReporter.report(ex);
        }
    }

    public static void division(int totalSum, int totalNumber)
        throws ArithmeticException, IOException {
        int average = totalSum / totalNumber;
        // Additional operations that may throw IOException...
        System.out.println("Average: " + average);
    }
}
```

The ExceptionReporter class is documented in rule ERR00-J.

## Compliant Solution (Java 1.7)

Java 1.7 allows a single catch block to catch multiple exceptions of different types, which prevents redundant code. This compliant solution catches the specific anticipated exceptions (ArithmeticException and IOException) and handles them with one catch clause. All other exceptions are permitted to propagate to the next catch clause of a try statement on the stack.

```java
import java.io.IOException;

public class DivideException {
    public static void main(String[] args) {
        try {
            division(200, 5);
            division(200, 0); // Divide by zero
        } catch (ArithmeticException | IOException ex) {
            ExceptionReporter.report(ex);
        }
    }
}
```
