

```
private volatile USCurrency currency;
// ...
public exampleClientCode() {
    Thread t1 = new Thread(new Runnable() {
        @Override public void run() {
            currency = USCurrency.Builder.newInstance().
                    setQuarters(1).setDimes(1).build();
        }
    });
    t1.start();

    Thread t2 = new Thread(new Runnable() {
        @Override public void run() {
            currency = USCurrency.Builder.newInstance().
                    setQuarters(2).setDimes(2).build();
        }
    });
    t2.start();
// ...
}
```

Builder.newInstance() 工厂方法会使用所需的任何参数调用以获取 Builder 实例。可选参数通过构建器的 setter 方法设置。对象构建通过调用 build() 方法结束。此模式使 USCurrency 类不可变，因此是线程安全的。

请注意，currency 字段不能声明为 final，因为它被赋予一个新的不可变对象。但是，它声明为 volatile 以符合规则 VNA01-J。

当必须验证输入时，请确保在验证前对值进行防御性拷贝。（有关详细信息，请参见规则 OBJ06-J。）构建器类也符合规则 OBJ08-J，因为它维护了包含类作用域中定义的变量的副本。嵌套类中的私有成员优先级更高，因此保持了封装性。

### 风险评估

在多线程环境中使用方法链而不执行外部锁定可能导致非确定性行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| VNA04-J | 低 | 可能 | 中等 | P4 | L3 |

### 参考文献

- [API 2006]
- [Bloch 2008] 条目 2. 面对众多构造函数参数时，请考虑使用构建器

### VNA05-J. 读写 64 位值时确保原子性

Java 语言规范允许将 64 位 long 和 double 值视为两个 32 位值。例如，64 位写操作可以作为两个独立的 32 位操作执行。

根据 Java 语言规范，§17.7，“double 和 long 的非原子处理” [JLS 2005]：

此行为是特定于实现的；Java 虚拟机可以自由地对 long 和 double 值执行原子写入或分两部分写入。就 Java 编程语言内存模型而言，对非 volatile long 或 double 值的单次写入被视为两次独立写入：一次写入每个 32 位半部。这可能导致一种情况：一个线程从一次写入中看到 64 位值的前 32 位，而从另一次写入中看到后 32 位。

此行为可能导致在要求线程安全的代码中读取不确定的值。因此，多线程程序在读取或写入 64 位值时必须确保原子性。

### 不符合规范的代码示例

在此不符合规范的代码示例中，如果一个线程反复调用 assignValue() 方法，而另一个线程反复调用 printLong() 方法，则 printLong() 方法可能会偶尔打印一个 i 值，该值既不是零也不是 j 参数的值。

```
class LongContainer {
private long i = 0;

void assignValue(long j) {
i = j;
}

void printLong() {
    System.out.println("i = " + i);
}
```

A similar problem can occur when `i` is declared `double`.

### 符合规范的解决方案（Volatile）

此符合规范的解决方案将 `i` 声明为 volatile。对 volatile long 和 double 值的写入和读取始终是原子的。

```
class LongContainer {
    private volatile long i = 0;

    void assignValue(long j) {
        i = j;
    }

    void printLong() {
        System.out.println("i = " + i);
    }
}
```

It is important to ensure that the argument to the `assignValue()` method is obtained from a volatile variable or obtained as the result of an atomic read. Otherwise, a read of the variable argument can itself expose a vulnerability.

The semantics of `volatile` explicitly exclude any guarantee of the atomicity of compound operations that involve read-modify-write sequences such as incrementing a value. See rule VNA02-J for more information.

### 异常

VNA05-EX0：如果所有对 64 位 `long` 和 `double` 值的读取和写入都发生在同步区域内，则读/写的原子性得到保证。这要求该值仅通过类中的同步方法暴露，并且该值无法从其他代码（无论直接还是间接）访问。有关详细信息，请参见规则 VNA02。

VNA05-EX1：对于保证 64 位 `long` 和 `double` 值以原子操作读取和写入的平台，可以忽略此规则。但是，请注意，此类保证在不同平台之间不可移植。

### 风险评估

未能确保多线程应用程序中涉及 64 位值的操作的原子性，可能导致读取和写入不确定的值。但是，许多 JVM 即使在规范不要求的情况下，也会以原子方式读取和写入 64 位值。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| VNA05-J | 低 | 不太可能 | 中等 | P2 | L3 |

**自动检测** 某些静态分析工具能够检测违反此规则的情况。

### 相关指南

**MITRE CWE** CWE-667. 锁定不当

### 参考文献

- [Goetz 2006a] 3.1.2，非原子 64 位操作
- [Goetz 2004c]
- [JLS 2005] §17.7，double 和 long 的非原子处理

## 锁定 (LCK)

### 规则

| 规则 | 页码 |
| :--- | :--- |
| LCK001-J. 使用私有 final 锁定对象同步可能与不可信代码交互的类 | 332 |
| LCK01-J. 不要对可能被重用的对象进行同步 | 339 |
| LCK02-J. 不要对 getClass() 返回的类对象进行同步 | 343 |
| LCK03-J. 不要对高级并发对象的内置锁进行同步 | 347 |
| LCK04-J. 如果底层集合可访问，请不要对集合视图进行同步 | 348 |
| LCK05-J. 同步可由不可信代码修改的静态字段的访问 | 351 |
| LCK06-J. 不要使用实例锁保护共享静态数据 | 352 |
| LCK07-J. 通过以相同顺序请求和释放锁来避免死锁 | 355 |
| LCK08-J. 确保在异常条件下释放活动持有的锁 | 365 |
| LCK09-J. 持有锁时不要执行可能阻塞的操作 | 370 |
| LCK10-J. 不要使用不正确形式的双重检查锁定惯用法 | 375 |
| LCK11-J. 使用不承诺其锁定策略的类时，避免客户端锁定 | 381 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| LCK00-J | 低 | 可能 | 中等 | P4 | L3 |
| LCK01-J | 中等 | 可能 | 中等 | P8 | L2 |
| LCK02-J | 中等 | 可能 | 中等 | P8 | L2 |
| LCK03-J | 中等 | 可能 | 中等 | P8 | L2 |
| LCK04-J | 低 | 可能 | 中等 | P4 | L3 |
| LCK05-J | 低 | 可能 | 中等 | P4 | L3 |
| LCK06-J | 中等 | 可能 | 中等 | P8 | L2 |
| LCK07-J | 低 | 很可能 | 高 | P3 | L3 |
| LCK08-J | 低 | 很可能 | 低 | P9 | L2 |
| LCK09-J | 低 | 可能 | 高 | P2 | L3 |
| LCK10-J | 低 | 可能 | 中等 | P4 | L3 |
| LCK11-J | 低 | 可能 | 中等 | P4 | L3 |

### LCK00-J. 使用私有 final 锁定对象同步可能与不可信代码交互的类

同步对共享可变变量的访问有两种方法：方法同步和块同步。声明为 synchronized 的方法和对 this 引用进行同步的块都使用对象的监视器（即其内置锁）。攻击者可以通过获取并无限期持有可访问类的内置锁来操纵系统以触发竞争和死锁，从而导致拒绝服务 (DoS)。

防止此漏洞的一种技术是私有锁定对象惯用法 [Bloch 2001]。此惯用法使用类中声明的私有 final java.lang.Object 实例关联的内置锁，而不是对象本身的内置锁。此惯用法要求在类的方法中使用同步块，而不是使用同步方法。类的方法与敌对类的方法之间的锁竞争变得不可能，因为敌对类无法访问私有 final 锁定对象。

静态方法和状态也共享此漏洞。当静态方法声明为 synchronized 时，它在其任何语句之前获取类对象的内置锁。

