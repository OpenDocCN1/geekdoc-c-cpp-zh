

```
public static void division(int totalSum, int totalNumber)
throws ArithmeticException, IOException {
int average = totalSum / totalNumber;
// Additional operations that may throw IOException...
System.out.println("Average: " + average);
}
```

## 异常

ERR08J-EX0: catch 块可以捕获所有异常，以便在重新抛出之前对其进行处理（例如，在调用堆栈离开信任边界之前过滤异常中的敏感信息）。有关更多信息，请参阅规则 ERR01-J 和弱点 CWE 7 及 CWE 388。在这种情况下，catch 块应捕获 Throwable 而非 Exception 或 RuntimeException。

This code sample catches all exceptions and wraps them in a custom DoSomethingException before rethrowing them.

```
class DoSomethingException extends Exception {
public DoSomethingException(Throwable cause) {
super(cause);
}
// other methods
};
private void doSomething() throws DoSomethingException {
try {
// code that might throw an Exception
} catch (Throwable t) {
throw new DoSomethingException(t);
}
}
```

Exception wrapping is a common technique to safely handle unknown exceptions. For another example, see rule ERR06-J.

ERR08J-EX1: Task processing threads such as worker threads in a thread pool or the Swing event dispatch thread are permitted to catch RuntimeException when they call untrusted code through an abstraction such as the Runnable interface [Goetz 2006a, p. 161].

ERR08J-EX2: Systems that require substantial fault tolerance or graceful degradation are permitted to catch and log general exceptions such as `Throwable` at appropriate levels of abstraction. For example:

- A real-time control system that catches and logs all exceptions at the outermost layer, followed by warm-starting the system so that real-time control can continue. Such approaches are clearly justified when program termination would have safety-critical or mission-critical consequences.

- A system that catches all exceptions that propagate out of each major subsystem, logs the exceptions for later debugging, and subsequently shuts down the failing subsystem (perhaps replacing it with a much simpler, limited-functionality version) while continuing other services.

### 风险评估

Catching `NullPointerException` may mask an underlying null dereference, degrade application performance, and result in code that is hard to understand and maintain. Likewise, catching `RuntimeException`, `Exception`, or `Throwable` may unintentionally trap other exception types and prevent them from being handled properly.

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ERR08-J | 中 | 可能 | 中 | P12 | L1 |

## ERR09-J. 不允许不可信代码终止 JVM

Invocation of `System.exit()` terminates the Java Virtual Machine (JVM), consequently terminating all running programs and threads. This can result in denial of service (DoS) attacks. For example, a call to `System.exit()` that is embedded in Java Server Pages (JSP) code can cause a web server to terminate, preventing further service for users. Programs must prevent both inadvertent and malicious calls to `System.exit()`. Additionally, programs should perform necessary cleanup actions when forcibly terminated (for example, by using the Windows Task Manager, POSIX `kill` command, or other mechanisms).

### 不符合规范的代码示例

This noncompliant code example uses `System.exit()` to forcibly shutdown the JVM and terminate the running process. The program lacks a security manager; consequently, it lacks the capability to check whether the caller is permitted to invoke `System.exit()`.

```
public class InterceptExit {
public static void main(String[] args) {
// ...
System.exit(1); // Abrupt exit
System.out.println("This never executes");
}
}
```

### 符合规范的解决方案

This compliant solution installs a custom security manager PasswordSecurityManager that overrides the checkExit() method defined in the SecurityManager class. This override is required to enable invocation of cleanup code before allowing the exit. The default checkExit() method in the SecurityManager class lacks this facility.

```
class PasswordSecurityManager extends SecurityManager {
private boolean isExitAllowedFlag;
public PasswordSecurityManager() {
super();
isExitAllowedFlag = false;
}
public boolean isExitAllowed() {
return isExitAllowedFlag;
}
@Override
public void checkExit(int status) {
if (!isExitAllowed()) {
throw new SecurityException();
}
super.checkExit(status);
}
public void setExitAllowed(boolean f) {
isExitAllowedFlag = f;
}
public static void main(String[] args) {
PasswordSecurityManager secManager =
new PasswordSecurityManager();
System.setSecurityManager(secManager);
try {
System.exit(1); // Abrupt exit call
} catch (Throwable x) {
    if (x instanceof SecurityException) {
        System.out.println("Intercepted System.exit()");
        // Log exception
    } else { // Forward to exception handler
    }
}
// ...
secManager.setExitAllowed(true); // Permit exit
// System.exit() will work subsequently
// ...
}
}
```

This implementation uses an internal flag to track whether the exit is permitted. The method setExitAllowed() sets this flag. The checkExit() method throws a SecurityException when the flag is unset (that is, false). Because this flag is not initially set, normal exception processing bypasses the initial call to System.exit(). The program catches the SecurityException and performs mandatory cleanup operations, including logging the exception. The System.exit() method is enabled only after cleanup is complete.

### 异常

ERR09-EX0: It is permissible for a command-line utility to call System.exit(), for example, when the required number of arguments are not input [Bloch 2008, ESA 2005].

### 风险评估

Allowing unauthorized calls to System.exit() may lead to denial of service.

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ERR09-J | 低 | 不太可能 | 中 | P2 | L3 |

### 相关指南

MITRE CWE CWE-382, J2EE bad practices: Use of System.exit()

## 参考文献

- [API 2006] Method checkExit(), class Runtime, method addShutdownHook
- [Austin 2000] Writing a Security Manager
- [Darwin 2004] 9.5, The Finalize Method
- [ESA 2005] Rule 78. Restrict the use of the System.exit method
- [Goetz 2006a] 7.4, JVM Shutdown
- [Kalinovsky 2004] Chapter 16, Intercepting a Call to System.exit

本页故意留空

## 可见性和原子性 (VNA)

### 规则

| 规则 | 页码 |
| :--- | :--- |
| VNA00-J. Ensure visibility when accessing shared primitive variables | 302 |
| VNA01-J. Ensure visibility of shared references to immutable objects | 306 |
| VNA02-J. Ensure that compound operations on shared variables are atomic | 309 |
| VNA03-J. Do not assume that a group of calls to independently atomic methods is atomic | 317 |
| VNA04-J. Ensure that calls to chained methods are atomic | 323 |
| VNA05-J. Ensure atomicity when reading and writing 64-bit values | 328 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| VNA00-J | 中 | 可能 | 中 | P8 | L2 |
| VNA01-J | 低 | 可能 | 中 | P4 | L3 |
| VNA02-J | 中 | 可能 | 中 | P8 | L2 |
| VNA03-J | 低 | 可能 | 中 | P4 | L3 |
| VNA04-J | 低 | 可能 | 中 | P4 | L3 |
| VNA05-J | 低 | 不太可能 | 中 | P2 | L3 |

### VNA00-J. 访问共享原始变量时确保可见性

Reading a shared primitive variable in one thread may not yield the value of the most recent write to the variable from another thread. Consequently, the thread may observe a stale value of the shared variable. To ensure the visibility of the most recent update, either the variable must be declared volatile or the reads and writes must be synchronized.

Declaring a shared variable volatile guarantees visibility in a thread-safe manner only when both of the following conditions are met:

- A write to a variable is independent from its current value.
- A write to a variable is independent from the result of any nonatomic compound operations involving reads and writes of other variables. (See rule VNA02-J for more information.)

The first condition can be relaxed when you can be sure that only one thread will ever update the value of the variable [Goetz 2006a]. However, code that relies on single-thread confinement is error prone and difficult to maintain. This design approach is permitted under this rule but is discouraged.

Synchronizing the code makes it easier to reason about its behavior and is frequently more secure than simply using the volatile keyword. However, synchronization has somewhat higher performance overhead and can result in thread contention and deadlocks when used excessively.

Declaring a variable volatile or correctly synchronizing the code both guarantee that 64-bit primitive long and double variables are accessed atomically. For more information on sharing those variables among multiple threads, see rule VNA05-J.

### 不符合规范的代码示例（非 volatile 标志）

This noncompliant code example uses a shutdown() method to set the nonvolatile done flag that is checked in the run() method.

