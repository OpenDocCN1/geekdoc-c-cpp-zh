

Java 为程序终止提供了两种选项：Runtime.exit()（这等同于 System.exit()）和 Runtime.halt()。

## Runtime.exit()

Runtime.exit() 是退出程序的典型方式。根据 Java API [API 06]，Runtime.exit() 通过启动其关闭序列来终止当前运行的 Java 虚拟机。此方法不会正常返回。参数用作状态码；按照惯例，非零状态码表示异常终止。

虚拟机的关闭序列包含两个阶段。在第一阶段，所有已注册的关闭钩子（如果有）会以未指定的顺序启动，并允许并发运行直到完成。在第二阶段，如果已启用退出时终结，则会运行所有未调用的终结器。一旦执行此操作，虚拟机就会停止。

如果在虚拟机已开始其关闭序列后调用此方法，那么如果正在运行关闭钩子，此方法将无限期阻塞。如果关闭钩子已运行且已启用退出时终结，那么如果状态码非零，此方法将使用给定的状态码停止虚拟机；否则，它将无限期阻塞。

System.exit() 方法是调用此方法的常规且便捷的方式。

Runtime.addShutdownHook() 方法可用于自定义 Runtime.exit() 以在程序终止时执行其他操作。

此方法使用一个 Thread，该线程必须已初始化但未启动。当 JVM 开始关闭时，线程会启动。因为 JVM 通常有固定的关闭时间，这些线程不应长时间运行，也不应尝试用户交互。

## Runtime.halt()

Runtime.halt() 与 Runtime.exit() 类似，但不会运行关闭钩子或终结器。根据 Java API [API 06]，Runtime.halt() 强制终止当前运行的 Java 虚拟机。此方法不会正常返回。

应极其谨慎地使用此方法。与 exit 方法不同，此方法不会导致启动关闭钩子，并且如果已启用退出时终结，也不会运行未调用的终结器。如果关闭序列已启动，则此方法不会等待任何正在运行的关闭钩子或终结器完成工作。

Java 程序在退出时不会刷新未写入的缓冲数据或关闭打开的文件，因此程序必须手动执行这些操作。程序还必须执行涉及外部资源的任何其他清理操作，例如释放共享锁。

## 不符合规范的代码示例

此示例创建一个新文件，向其中输出一些文本，并使用 Runtime.exit() 突然退出。因此，文件可能会在文本实际写入之前被关闭。

```java
public class CreateFile {
    public static void main(String[] args)
        throws FileNotFoundException {
        final PrintStream out =
            new PrintStream(new BufferedOutputStream(
                new FileOutputStream("foo.txt")));
        out.println("hello");
        Runtime.getRuntime().exit(1);
    }
}
```

## 符合规范的解决方案（Close()）

此解决方案在退出前显式关闭文件。

```java
public class CreateFile {
    public static void main(String[] args)
        throws FileNotFoundException {
        final PrintStream out =
            new PrintStream(new BufferedOutputStream(
                new FileOutputStream("foo.txt")));
        try {
            out.println("hello");
        } finally {
            try {
                out.close();
            } catch (IOException x) {
                // handle error
            }
        }
        Runtime.getRuntime().exit(1);
    }
}
```

## 符合规范的解决方案（关闭钩子）

此符合规范的解决方案添加一个关闭钩子来关闭文件。该钩子由 Runtime.exit() 调用，并在 JVM 停止之前被调用。

```java
public class CreateFile {
    public static void main(String[] args)
        throws FileNotFoundException {
        final PrintStream out =
            new PrintStream(new BufferedOutputStream(
                new FileOutputStream("foo.txt")));
        Runtime.getRuntime().addShutdownHook(new Thread(new Runnable() {
            public void run() {
                out.close();
            }
        }));
        out.println("hello");
        Runtime.getRuntime().exit(1);
    }
}
```

## 不符合规范的代码示例（Runtime.halt()）

此不符合规范的代码示例调用 Runtime.halt() 而不是 Runtime.exit()。Runtime.halt() 方法在不调用任何关闭钩子的情况下停止 JVM；因此，文件未被正确写入或关闭。

```java
public class CreateFile {
    public static void main(String[] args)
        throws FileNotFoundException {
        final PrintStream out =
            new PrintStream(new BufferedOutputStream(
                new FileOutputStream("foo.txt")));
        Runtime.getRuntime().addShutdownHook(new Thread(new Runnable() {
            public void run() {
                out.close();
            }
        }));
        out.println("hello");
        Runtime.getRuntime().halt(1);
    }
}
```

## 不符合规范的代码示例（信号）

当用户强制退出程序时，例如按下 Ctrl + C 键或使用 kill 命令，JVM 会突然终止。虽然无法捕获此事件，但程序在退出前仍应执行任何强制性清理操作。此不符合规范的代码示例未能做到这一点。

```java
public class InterceptExit {
    public static void main(String[] args)
        throws FileNotFoundException {
        InputStream in = null;
        try {
            in = new FileInputStream("file");
            System.out.println("Regular code block");
            // Abrupt exit such as ctrl + c key pressed
            System.out.println("This never executes");
        }
        finally {
            if (in != null) {
                try {
                    in.close(); // this never executes either
                }
                catch (IOException x) {
                    // handle error
                }
            }
        }
    }
}
```

## 符合规范的解决方案（addShutdownHook()）

使用 java.lang.Runtime 的 addShutdownHook() 方法来协助在发生突然终止时执行清理操作。当启动突然终止时，JVM 会启动关闭钩子线程；关闭钩子与其他 JVM 线程并发运行。

根据 Java API [API 2006]，类 Runtime，方法 addShutdownHook()：

关闭钩子只是一个已初始化但未启动的线程。当虚拟机开始其关闭序列时，它会以未指定的顺序启动所有已注册的关闭钩子，并让它们并发运行。当所有钩子都完成后，如果已启用退出时终结，它将运行所有未调用的终结器。最后，虚拟机将停止。一旦关闭序列开始，只能通过调用 halt 方法来停止，该方法强制终止虚拟机。一旦关闭序列开始，就无法注册新的关闭钩子或注销先前注册的钩子。

必须采取一些预防措施，因为 JVM 在关闭期间可能处于敏感状态。关闭钩子线程应该

- 轻量且简单。
- 线程安全。
- 访问数据时持有锁，完成后释放这些锁。
- 避免依赖系统服务，因为服务本身可能正在关闭（例如，日志记录器可能从另一个钩子关闭）。

为了避免关闭操作之间的竞争条件或死锁，最好通过使用单个关闭钩子从一个线程运行一系列关闭任务 [Goetz 2006a]。此符合规范的解决方案展示了安装钩子的标准方法。

```java
public class Hook {
    public static void main(String[] args) {
        try {
            final InputStream in = new FileInputStream("file");
            Runtime.getRuntime().addShutdownHook(new Thread() {
                public void run() {
                    // Log shutdown and close all resources
                    in.close();
                }
            });
        } // ...

        // catch (IOException x) {
        // handle error
        // catch (FileNotFoundException x) {
        // handle error
        }
    }
}
```

JVM 可能因外部原因而中止，例如外部 SIGKILL 信号（POSIX）或 TerminateProcess() 调用（Windows），或由本地方法导致的内存损坏。在此类情况下，关闭钩子可能无法按预期执行，因为 JVM 无法保证它们会按预期执行。

## 风险评估

在程序终止时未能执行必要的清理操作可能会导致系统处于不一致状态。

