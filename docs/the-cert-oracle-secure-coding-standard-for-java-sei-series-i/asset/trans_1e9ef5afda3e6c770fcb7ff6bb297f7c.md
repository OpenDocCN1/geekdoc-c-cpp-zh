
filter(t);
}});
}
// Default implementations of setExceptionReporter() and report()
}

其他线程可以看到外部类的 this 引用，因为它由内部类发布。此外，如果类被子类化，处理程序的不合规代码示例中描述的问题将再次出现。

### 合规解决方案

使用私有构造函数和公共静态工厂方法，安全地发布从构造函数内部调用 filter() 方法的异常报告器 [Goetz 2006a]。

```
public class DefaultExceptionReporter implements ExceptionReporter {
private final DefaultExceptionReporter defaultER;

private DefaultExceptionReporter(ExceptionReporter excr) {
defaultER = new DefaultExceptionReporter(excr) {
public void report(Throwable t) {
filter(t);
}
};
}

public static DefaultExceptionReporter newInstance(
ExceptionReporter excr) {
DefaultExceptionReporter der = new DefaultExceptionReporter(excr);
excr.setExceptionReporter(der.defaultER);
return der;
}
// Default implementations of setExceptionReporter() and report()
}
```

由于构造函数是私有的，不可信代码无法创建该类的实例；因此，this 引用无法逸出。使用公共静态工厂方法创建新实例还可以防止对内部对象状态的不可信操作以及部分初始化对象的发布。有关更多信息，请参见规则 TSM03-J。

### 不合规代码示例（线程）

此不合规代码示例在构造函数内部启动一个线程。

```
final class ThreadStarter implements Runnable {
  public ThreadStarter() {
    Thread thread = new Thread(this);
    thread.start();
  }

  @Override public void run() {
    // ...
  }
}
```

新线程可以访问当前对象的 this 引用 [Goetz 2002]、[Goetz 2006a]。值得注意的是，Thread() 构造函数与 ThreadStarter 类无关。

### 合规解决方案（线程）

此合规解决方案在方法中而非构造函数中创建并启动线程。

```
final class ThreadStarter implements Runnable {
  public void startThread() {
    Thread thread = new Thread(this);
    thread.start();
  }

  @Override public void run() {
    // ...
  }
}
```

### 异常

TSM01-EX0：在构造函数中创建线程是安全的，前提是线程在对象构造完成之前不启动，因为对线程调用 start() 发生在已启动线程中的任何操作之前 [JLS 2005]。

尽管此代码示例在构造函数中创建了引用 this 的线程，但该线程仅在从 startThread() 方法调用其 start() 方法时才启动 [Goetz 2002]、[Goetz 2006a]。

```
final class ThreadStarter implements Runnable {
    Thread thread;
    public ThreadStarter() {
        thread = new Thread(this);
    }
    public void startThread() {
        thread.start();
    }
    @Override public void run() {
        // ...
    }
}
```

TSM01-EX1：规则 TSM02-J 中描述的 ObjectPreserver 模式 [Grand 2002] 的使用是安全的，并且是允许的。

### 风险评估

允许 this 引用逸出可能导致初始化不当和运行时异常。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|------|--------|--------|----------|--------|------|
| TSM01-J | 中等 | 可能 | 高 | P4 | L3 |

### 参考文献

- [JLS 2005] 关键字 this
- [Goetz 2002]
- [Goetz 2006a] 第 3.2 节，发布与逸出
- [Grand 2002] 第 5 章，创建型模式，单例

## TSM02-J. 类初始化期间不要使用后台线程

在类初始化期间启动和使用后台线程可能导致类初始化循环和死锁。例如，负责执行类初始化的主线程可能会阻塞等待后台线程，而后台线程又会等待主线程完成类初始化。例如，在类初始化期间在后台线程中建立数据库连接时可能会出现此问题 [Bloch 2005b]。因此，程序必须确保在启动任何线程之前类初始化已完成。

### 不合规代码示例（后台线程）

在此不合规代码示例中，静态初始化器作为类初始化的一部分启动一个后台线程。后台线程尝试初始化数据库连接，但应等待 ConnectionFactory 类的所有成员（包括 dbConnection）都已初始化。

```
public final class ConnectionFactory {
    private static Connection dbConnection;
    // Other fields ...

    static {
        Thread dbInitializerThread = new Thread(new Runnable() {
            @Override public void run() {
                // Initialize the database connection
                try {
                    dbConnection = DriverManager.getConnection("connection string");
                } catch (SQLException e) {
                    dbConnection = null;
                }
            }
        });
        // Other initialization, for example, start other threads

        dbInitializerThread.start();
        try {
            dbInitializerThread.join();
        } catch (InterruptedException ie) {
            throw new AssertionError(ie);
        }
    }

    public static Connection getConnection() {
        if (dbConnection == null) {
            throw new IllegalStateException("Error initializing connection");
        }
        return dbConnection;
    }
}
```

```
public static void main(String[] args) {
    // ...
    Connection connection = getConnection();
}
```

静态初始化的字段在对其他线程可见之前保证已完全构造（有关更多信息，请参见规则 TSM03-J）。因此，后台线程必须等待主（或前台）线程完成初始化后才能继续。但是，ConnectionFactory 类的主线程调用 join() 方法，该方法等待后台线程完成。这种相互依赖会导致类初始化循环，从而导致死锁情况 [Bloch 2005b]。

同样，从构造函数启动线程也是不合适的（有关更多信息，请参见规则 TSM01-J）。创建执行重复任务的计时器，并从负责初始化的代码中启动这些计时器，也会引入活跃性问题。

### 合规解决方案（静态初始化器，无后台线程）

此合规解决方案在主线程上初始化所有字段，而不是从静态初始化器生成后台线程。

```
public final class ConnectionFactory {
    private static Connection dbConnection;
    // Other fields ...

    static {
        // Initialize a database connection
        try {
            dbConnection = DriverManager.getConnection("connection string");
        } catch (SQLException e) {
            dbConnection = null;
        }
    }
    // Other initialization (do not start any threads)
}
// ...
```

### 合规解决方案（ThreadLocal）

此合规解决方案从 ThreadLocal 对象初始化数据库连接，以便每个线程都可以获得其自己的唯一连接实例。

```
public final class ConnectionFactory {
    private static final ThreadLocal<Connection> connectionHolder =
        new ThreadLocal<Connection>() {
            @Override public Connection initialValue() {
                try {
                    Connection dbConnection =
                        DriverManager.getConnection("connection string");
                    return dbConnection;
                } catch (SQLException e) {
                    return null;
                }
            }
        };
    // Other fields ...
    static {
        // Other initialization (do not start any threads)
    }
    public static Connection getConnection() {
        Connection connection = connectionHolder.get();
        if (connection == null) {
            throw new IllegalStateException("Error initializing connection");
        }
        return connection;
    }
    public static void main(String[] args) {
        // ...
        Connection connection = getConnection();
    }
}
```

静态初始化器可用于初始化任何共享类字段。或者，可以从 initialValue() 方法初始化字段。

### 异常

TSM02-EX0：程序在类初始化期间可以启动后台线程（或多个线程），前提是该线程无法访问任何字段。例如，以下 ObjectPreserver 类（基于 [Grand 2002]）提供了一种存储对象引用的机制，即使对象不再被取消引用，也可以防止对象被垃圾回收。
