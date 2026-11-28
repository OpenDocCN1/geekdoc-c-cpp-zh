

创建所需 happens-before 关系的同步。每个线程仅在同步的 createHelper() 方法中将非空值存储到其线程局部 perThreadInstance 中；因此，任何看到空值的线程都必须通过调用 createHelper() 来建立必要的 happens-before 关系。

```java
final class Foo {
    private final ThreadLocal<Foo> perThreadInstance =
            new ThreadLocal<Foo>();
    private Helper helper = null;

    public Helper getHelper() {
        if (perThreadInstance.get() == null) {
            createHelper();
        }
        return helper;
    }

    private synchronized void createHelper() {
        if (helper == null) {
            helper = new Helper();
        }
        // Any non-null value can be used as an argument to set()
        perThreadInstance.set(this);
    }
}
```

### 合规解决方案（不可变）

在此合规解决方案中，假设 Helper 类是不可变的。Java 内存模型（JMM）保证不可变对象在对任何其他线程可见之前已完全构造。此外，getHelper() 方法中的块同步足以确保所有能够看到 helper 字段非空值的方法都对 helper 引用的更新具有适当的 happens-before 关系。这种同步与前述 JMM 保证相结合，确保只有完全初始化的 Helper 对象对看到非空值的线程可见。因此，此合规解决方案正确地创建了所需的两个 happens-before 关系。

```java
public final class Helper {
    private final int n;

    public Helper(int n) {
        this.n = n;
    }
}
```

```
// Other fields and methods, all fields are final
}

final class Foo {
    private Helper helper = null;

    public Helper getHelper() {
        if (helper == null) {
            synchronized (this) {
                if (helper == null) {
                    helper = new Helper();
                }
            }
        }
        return helper;
    }
}
```

### 异常

LCK10-EX0：对于 32 位原始值（例如 `int` 或 `Float`），允许使用双重检查锁定习语的非合规形式 [Pugh 2004]，尽管不鼓励这种用法。非合规形式在看到原始值已初始化版本的线程之间建立了必要的 happens-before 关系。第二个 happens-before 关系（用于引用对象字段的初始化）没有实际价值，因为对最多 32 位原始值的非同步读写保证是原子的。因此，在这种情况下，非合规形式建立了唯一需要的 happens-before 关系。但是，请注意，非合规形式对 `long` 或 `double` 无效，因为对 64 位原始值的非同步读写缺乏原子性保证，因此需要第二个 happens-before 关系来保证所有线程只看到完全赋值的 64 位值。（参见规则 VNA05-J。）

### 风险评估

使用双重检查锁定习语的错误形式可能导致同步问题，并可能暴露部分初始化的对象。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| LCK10-J | 低 | 可能 | 中等 | P4 | L3 |

### 相关指南

MITRE CWE CWE-609. 双重检查锁定

### 参考文献

- [API 2006]
- [Bloch 2001] 第 48 条。同步对共享可变数据的访问
- [Bloch 2008] 第 71 条。审慎使用延迟初始化
- [JLS 2005] §12.4. 类和接口的初始化
- [Pugh 2004]

## LCK11-J. 使用不承诺其锁定策略的类时避免客户端锁定

根据 Goetz 及其同事 [Goetz 2006a]：

客户端锁定涉及使用对象 X 用于保护其自身状态的锁来保护使用某个对象 X 的客户端代码。要使用客户端锁定，您必须知道 X 使用什么锁。

当线程安全类承诺并明确记录其锁定策略时，客户端锁定是可以接受的，但 Goetz 及其同事警告不要滥用它 [Goetz 2006a]：

如果为类添加另一个原子操作的扩展很脆弱，因为它将类的锁定代码分布在对象层次结构中的多个类上，那么客户端锁定更加脆弱，因为它涉及将类 C 的锁定代码放入与 C 完全无关的类中。在不承诺其锁定策略的类上使用客户端锁定时应格外小心。

支持客户端锁定的类的文档应明确说明其适用性。例如，类 `java.util.concurrent.ConcurrentHashMap <K, V>` 不应用于客户端锁定，因为其文档 [API 2006] 说明：

但是，尽管所有操作都是线程安全的，检索操作不涉及锁定，也没有任何支持以阻止所有访问的方式锁定整个表。在依赖其线程安全但不依赖其同步细节的程序中，此类与 `HashTable` 完全互操作。

仅当类的文档推荐时，才允许使用客户端锁定。例如，java.util.Collections 类的 synchronizedList() 包装器方法的文档 [API 2006] 说明：

为了保证串行访问，至关重要的是，对支撑列表的所有访问都通过返回的列表完成。用户在遍历返回的列表时必须手动对其进行同步。不遵循此建议可能导致非确定性行为。

当支撑列表对不受信任的客户端不可访问时，此建议与规则 LCK04-J 一致。

### 不合规代码示例（内置锁）

此不合规代码示例使用了一个无法重构的线程安全 Book 类。重构可能不可能，例如，当源代码无法审查或该类是无法扩展的通用库的一部分时。

```java
final class Book {
    // Could change its locking policy in the future
    // to use private final locks
    private final String title;
    private Calendar dateIssued;
    private Calendar dateDue;

    Book(String title) {
        this.title = title;
    }

    public synchronized void issue(int days) {
        dateIssued = Calendar.getInstance();
        dateDue = Calendar.getInstance();
        dateDue.add(dateIssued.DATE, days);
    }

    public synchronized Calendar getDueDate() {
        return dateDue;
    }
}
```

该类未承诺其锁定策略（即，它保留在不通知的情况下更改其锁定策略的权利）。此外，它未记录调用者可以安全地使用客户端锁定。BookWrapper 客户端类在 renew() 方法中通过对 Book 实例进行同步来使用客户端锁定。

```
// Client
public class BookWrapper {
    private final Book book;

    BookWrapper(Book book) {
        this.book = book;
    }

    public void issue(int days) {
        book.issue(days);
    }

    public Calendar getDueDate() {
        return book.getDueDate();
    }

    public void renew() {
        synchronized (book) {
        if (book.getDueDate().before(Calendar.getInstance())) {
            throw new IllegalStateException("Book overdue");
        } else {
            book.issue(14); // Issue book for 14 days
        }
        }
    }
}
```

如果 Book 类将来更改其同步策略，BookWrapper 类的锁定策略可能会悄然失效。例如，如果 Book 被修改为使用规则 LCK00-J 推荐的私有最终锁对象，则 BookWrapper 类的锁定策略将失效。这是因为调用 BookWrapper.getDueDate() 的线程将使用其新锁定策略对线程安全的 Book 执行操作。然而，调用 renew() 方法的线程将始终对 Book 实例的内置锁进行同步。因此，实现将使用两个不同的锁。

### 合规解决方案（私有最终锁对象）

此合规解决方案使用私有最终锁对象，并使用此锁同步 BookWrapper 类的方法。

