
Java provides two options for program termination: Runtime.exit() (this is equivalent to System.exit()) and Runtime.halt().

## Runtime.exit()

Runtime.exit() is the typical way of exiting a program. According to the Java API [API 06], Runtime.exit() terminates the currently running Java virtual machine by initiating its shutdown sequence. This method never returns normally. The argument serves as a status code; by convention, a nonzero status code indicates abnormal termination.

The virtual machine's shutdown sequence consists of two phases. In the first phase all registered shutdown hooks, if any, are started in some unspecified order and allowed to run concurrently until they finish. In the second phase all uninvoked finalizers are run if finalization-on-exit has been enabled. Once this is performed the virtual machine halts.

If this method is invoked after the virtual machine has begun its shutdown sequence, then if shutdown hooks are being run, this method will block indefinitely. If shutdown hooks have already been run and on-exit finalization has been enabled, then this method halts the virtual machine with the given status code if the status is nonzero; otherwise, it blocks indefinitely.

The System.exit() method is the conventional and convenient means of invoking this method.

The Runtime.addShutdownHook() method can be used to customize Runtime.exit() to perform additional actions at program termination.

This method uses a Thread, which must be initialized but unstarted. The thread starts when the JVM begins to shut down. Because the JVM usually has a fixed time to shut down, these threads should not be long-running and should not attempt user interaction.

## Runtime.halt()

Runtime.halt() is similar to Runtime.exit() but does not run shutdown hooks or finalizers. According to the Java API [API 06], Runtime.halt() forcibly terminates the currently running Java virtual machine. This method never returns normally.

This method should be used with extreme caution. Unlike the exit method, this method does not cause shutdown hooks to be started and does not run uninvoked finalizers if finalization-on-exit has been enabled. If the shutdown sequence has already been initiated, then this method does not wait for any running shutdown hooks or finalizers to finish their work.

Java programs do not flush unwritten buffered data or close open files when they exit, so programs must perform these operations manually. Programs must also perform any other cleanup that involves external resources, such as releasing shared locks.

## Noncompliant Code Example

This example creates a new file, outputs some text to it, and abruptly exits using Runtime.exit(). Consequently, the file may be closed without the text actually being written.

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

## Compliant Solution (Close())

This solution explicitly closes the file before exiting.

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

## Compliant Solution (Shutdown Hook)

This compliant solution adds a shutdown hook to close the file. This hook is invoked by Runtime.exit() and is called before the JVM is halted.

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

## Noncompliant Code Example (Runtime.halt())

This noncompliant code example calls Runtime.halt() instead of Runtime.exit(). The Runtime.halt() method stops the JVM without invoking any shutdown hooks; consequently the file is not properly written to or closed.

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

## Noncompliant Code Example (Signal)

When a user forcibly exits a program, for example by pressing the ctrl + c keys or by using the kill command, the JVM terminates abruptly. Although this event cannot be captured, the program should nevertheless perform any mandatory cleanup operations before exiting. This noncompliant code example fails to do so.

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

## Compliant Solution (addShutdownHook())

Use the addShutdownHook() method of java.lang.Runtime to assist with performing cleanup operations in the event of abrupt termination. The JVM starts the shutdown hook thread when abrupt termination is initiated; the shutdown hook runs concurrently with other JVM threads.

According to the Java API [API 2006], Class Runtime, method addShutdownHook():

A shutdown hook is simply an initialized but unstarted thread. When the virtual machine begins its shutdown sequence it will start all registered shutdown hooks in some unspecified order and let them run concurrently. When all the hooks have finished it will then run all uninvoked finalizers if finalization-on-exit has been enabled. Finally, the virtual machine will halt. Once the shutdown sequence has begun it can be stopped only by invoking the halt method, which forcibly terminates the virtual machine. Once the shutdown sequence has begun it is impossible to register a new shutdown hook or de-register a previously registered hook.

Some precautions must be taken because the JVM might be in a sensitive state during shutdown. Shutdown hook threads should

- be lightweight and simple.
- be thread-safe.
- hold locks when accessing data and release those locks when done.
- avoid relying on system services, because the services themselves may be shutting down (for example, the logger may shut down from another hook).

To avoid race conditions or deadlock between shutdown actions, it may be better to run a series of shutdown tasks from one thread by using a single shutdown hook [Goetz 2006a]. This compliant solution shows the standard method to install a hook.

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

The JVM can abort for external reasons, such as an external SIGKILL signal (POSIX) or the TerminateProcess() call (Windows), or memory corruption caused by native methods. Shutdown hooks may fail to execute as expected in such cases because the JVM cannot guarantee that they will be executed as intended.

## Risk Assessment

Failure to perform necessary cleanup at program termination may leave the system in an inconsistent state.
