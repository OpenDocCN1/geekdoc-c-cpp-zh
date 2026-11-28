

```java
public interface Reporter {
    public void report(Throwable t);
}

public class ExceptionReporter {

    // Exception reporter that prints the exception
    // to the console (used as default)
    private static final Reporter PrintException = new Reporter() {
        public void report(Throwable t) {
            System.err.println(t.toString());
        }
    };

    // Stores the default reporter.
    // The default reporter can be changed by the user.
    private static Reporter Default = PrintException;

    // Helps change the default reporter back to
    // PrintException in the future
    public static Reporter getPrintException() {
        return PrintException;
    }

    public static Reporter getExceptionReporter() {
        return Default;
    }

    // May throw a SecurityException (which is unchecked)
    public static void setExceptionReporter(Reporter reporter) {
        // Custom permission
        ExceptionReporterPermission perm = new ExceptionReporterPermission("exc.reporter");
        SecurityManager sm = System.getSecurityManager();
        if (sm != null) {
            // Check whether the caller has appropriate permissions
            sm.checkPermission(perm);
        }
        // Change the default exception reporter
        Default = reporter;
    }
}
```

setExceptionReporter() 方法通过限制只有拥有目标为 exc.reporter 的自定义权限 Exception-ReporterPermission 的调用者才能更改异常报告器，从而防止恶意代码安装更详细的报告器，该报告器可能泄露敏感信息或将异常报告发送到不当位置（例如攻击者的计算机）。

```
try {
  // ...
} catch (IOException warning) {
  ExceptionReporter.getExceptionReporter().report(warning);
  // Recover from the exception...
}
```

任何拥有所需权限的客户端代码都可以使用记录错误或提供对话框（或两者兼有）的处理程序来覆盖 Exception-Reporter。例如，使用 Swing 的 GUI 客户端可能需要使用对话框来报告异常：

```
ExceptionReporter.setExceptionReporter(new ExceptionReporter() {
  public void report(Throwable exception) {
    JOptionPane.showMessageDialog(frame,
        exception.toString(),
        exception.getClass().getName(),
        JOptionPane.ERROR_MESSAGE);
  }
});
```

## 合规解决方案（子类化异常报告器并过滤敏感异常）

出于安全原因，有时必须向用户隐藏异常（有关详细信息，请参见规则 ERR01-J）。在这种情况下，一种可接受的方法是子类化 ExceptionReporter 类，并在覆盖默认 report() 方法的同时添加 filter() 方法。

```
class MyExceptionReporter extends ExceptionReporter {
  private static final Logger logger =
      Logger.getLogger("com.organization.Log");

  public static void report(Throwable t) {
    try {
        final Throwable filteredException =
            (t instanceof NonSensitiveException_1) ? t : filter(t);
    } finally {
        // Do any necessary user reporting
        // (show dialog box or send to console)
        if (filteredException instanceof NonSensitiveCommonException) {
            logger.log(Level.FINEST, "Loggable exception occurred", t);
        }
    }
  }

  public static Exception filter(Throwable t) {
    if (t instanceof SensitiveForLoggingException_1) {
        // Do not log sensitive information (blacklist)
        return new SensitiveCommonException();
    }
    // ...
    // Return for reporting to the user
    return new NonSensitiveCommonException();
  }
}
```

report() 方法接受 Throwable 实例，因此会处理所有错误、受检异常和未受检异常。过滤机制基于白名单方法，仅将非敏感异常传播给用户。禁止出现在日志文件中的异常可以以同样的方式进行过滤（有关详细信息，请参见规则 FIO13-J）。这种方法通过报告针对抽象层定制的异常，同时记录低级原因以供将来故障分析，从而提供异常链的优势 [Bloch 2008]。

## 不合规代码示例

如果线程在休眠或等待期间被中断，会抛出 java.lang.InterruptedException。但是，Runnable 接口的 run() 方法不能抛出受检异常，必须处理 InterruptedException。这个不合规代码示例捕获并抑制了 InterruptedException。

```
class Foo implements Runnable {
    public void run() {
        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            // Ignore
        }
    }
}
```

这段代码阻止了 run() 方法的调用者确定是否发生了中断异常。因此，调用方方法（如 Thread.start()）无法针对该异常采取行动 [Goetz 2006a]。同样，如果此代码在其自身线程中被调用，将阻止调用线程知道该线程已被中断。

## 合规解决方案

这个合规解决方案捕获 InterruptedException，并通过在当前线程上调用 interrupt() 方法来恢复中断状态。

```
class Foo implements Runnable {
    public void run() {
        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt(); // Reset interrupted status
        }
    }
}
```

因此，调用方法（或来自调用线程的代码）可以确定已发出中断 [Goetz 2006a]。

## 例外

ERR00J-EX0：在释放资源期间发生的异常可以被抑制，前提是未能释放资源不会影响未来的程序行为。释放资源的示例包括关闭文件、网络套接字、关闭线程等等。此类资源通常在 catch 或 finally 块中释放，并在后续执行中不再重用。因此，该异常无法通过资源耗尽以外的任何途径影响未来的程序行为。当资源耗尽得到妥善处理时，清理并记录异常以供将来改进就足够了；在这种情况下，不需要额外的错误处理。

ERR00-EX1：当在特定抽象级别无法从异常情况中恢复时，该级别的代码不得处理该异常情况。在这种情况下，必须抛出适当的异常，以便更高级别的代码可以捕获该异常情况并尝试恢复。这种情况最常见的实现是省略 catch 块，允许异常正常传播：

```
// When recovery is possible at higher levels
private void doSomething() throws FileNotFoundException {
  // Requested file does not exist; throws FileNotFoundException
  // Higher level code can handle it by displaying a
  // dialog box and asking the user for the file name
}
```

某些 API 可能会限制特定方法可抛出的异常。在这种情况下，可能需要捕获异常，并将其包装在允许的异常中，或将其转换为允许的异常之一。

```
public void myMethod() throws MyProgramException {
  // ...
  try {
    // Requested file does not exist
    // User is unable to supply the file name
  } catch (FileNotFoundException e) {
    throw new MyProgramException(e);
  }
  // ...
}
```

或者，当更高级别的代码也无法从特定异常中恢复时，可以将受检异常包装在未受检异常中并重新抛出。

ERR00-EX2：在扩展 Thread 类时，可以捕获并抑制 InterruptedException [Goetz 2006a]。实现线程中断策略的代码也可以抑制中断请求 [Goetz 2006a, p. 143]。

