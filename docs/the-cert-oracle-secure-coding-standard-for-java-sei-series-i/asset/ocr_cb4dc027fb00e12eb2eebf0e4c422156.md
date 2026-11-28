Omitting the null check means that the program fails more quickly than if the program had returned false and lets an invoking method discover the null value. A method that throws a NullPointerException without a null check must provide a precondition that the argument being passed to it is not null.

# Noncompliant Code Example (Explicit Null Checks)

This noncompliant code example is derived from the logging service null object design pattern described by Henney [Henney 2003]. The logging service is composed of two classes: one that prints the triggering activity's details to a disk file using the FileLog class and another that prints to the console using the ConsoleLog class. An interface, Log, defines a write() method that is implemented by the respective log classes. Method selection occurs polymorphically at runtime. The logging infrastructure is subsequently used by a Service class.

```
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