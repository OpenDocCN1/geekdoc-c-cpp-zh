

```
class MutableClass {
    private final Date date;
    private MutableClass(Date d) {
        // Noninstantiable and nonsubclassable
        this.date = new Date(d.getTime()); // Make defensive copy
    }

    public Date getDate() {
        return (Date) date.clone(); // Copy and return
    }

    public static MutableClass getInstance(MutableClass mc) {
        return new MutableClass(mc.getDate());
    }
}
```

当实例字段被声明为 final 时，此方法很有用。

## 合规方案（clone()）

此合规方案通过将 MutableClass 声明为 final、实现 Cloneable 接口，并提供一个执行对象深拷贝的 Object.clone() 方法，来提供所需的复制功能。

```
public final class MutableClass implements Cloneable {
    private final Date date;

    public MutableClass(Date d) {
        this.date = new Date(d.getTime());
    }

    public Date getDate() {
        return (Date) date.clone();
    }

    public void setDate(Date d) {
        this.date = (Date) d.clone();
    }

    public Object clone() throws CloneNotSupportedException {
        final MutableClass cloned = (MutableClass) super.clone();
        // manually copy mutable object
        cloned.date = (Date) date.clone();
        return cloned;
    }
}
```

请注意，clone() 方法必须手动克隆 Date 对象。当对象仅包含原始字段或引用不可变对象的字段时，此步骤通常不必要。但是，当字段包含唯一标识符或对象创建时间等数据时，clone() 方法必须为这些字段计算并分配适当的新值 [Bloch 2008]。

定义 clone() 方法的可变类必须声明为 final。这确保不可信代码无法声明覆盖 clone() 方法以创建伪实例的子类。clone() 方法应根据需要复制所有内部可变状态——在此合规示例中，即 Date 对象。

当不可信代码可以调用访问器方法并传递可变参数时，在将参数存储到任何实例字段之前，应对参数创建防御性副本。有关更多信息，请参见规则 OBJ06-J。在检索内部可变状态时，在将其返回给不可信代码之前，应对该状态创建防御性副本。有关更多信息，请参见规则 OBJ05-J。

如果不可信代码始终对从可变类接收的可变状态调用对象的 clone() 方法，并且仅在克隆副本上操作，那么防御性副本将是不必要的。不幸的是，不可信代码几乎没有动力这样做，而恶意代码则有充分动力表现不当。此合规方案为可信代码提供了一个 clone() 方法，并且还保证当访问器方法直接从不可信代码调用时，对象的状态不会被破坏。

## 合规方案（带 final 成员的 clone()）

当可变类的实例字段被声明为 final 且缺乏可访问的复制方法时，应提供一个 clone() 方法，如本合规方案所示。

```
public final class MutableClass implements Cloneable {
    private final Date date; // final field

    public MutableClass(Date d) {
        this.date = new Date(d.getTime()); // copy-in
    }

    public Date getDate() {
        return (Date) date.clone(); // copy and return
    }

    public Object clone() {
        Date d = (Date) date.clone();
        MutableClass cloned = new MutableClass(d);
        return cloned;
    }
}
```

调用者可以使用 clone() 方法获取此类可变类的实例。clone() 方法必须为 final 成员类创建一个新实例，并将原始状态复制到其中。需要新实例是因为成员类中可能没有可访问的复制方法。如果成员类将来发生演变，将新状态包含在手动复制中至关重要。最后，clone() 方法必须使用新创建的成员实例 (d) 创建并返回封装类 (MutableClass) 的新实例 [SCG 2009]。

定义 clone() 方法的可变类必须声明为 final。

## 合规方案（不可修改的 Date 包装器）

如果克隆或复制可变对象不可行或代价高昂，一种替代方案是创建一个不可修改的视图类。该类重写可变方法以抛出异常，从而保护可变类。

```
class UnmodifiableDateView extends Date {
    private Date date;

    public UnmodifiableDateView(Date date) {
        this.date = date;
    }

    public void setTime(Long date) {
        throw new UnsupportedOperationException();
    }

    // Override all other mutator methods
    // to throw UnsupportedOperationException
}

public final class MutableClass {
    private Date date;

    public MutableClass(Date d) {
        this.date = d;
    }

    public void setDate(Date d) {
        this.date = (Date) d.clone();
    }

    public UnmodifiableDateView getDate() {
        return new UnmodifiableDateView(date);
    }
}
```

## 异常

OBJ04-EX0：根据规则 OBJ07-J，敏感类不应可克隆。

## 风险评估

创建可变类而不提供复制功能，可能导致当实例传递给不可信代码时其实例数据被损坏。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| OBJ04-J | 低 | 可能 | 中等 | P6 | L2 |

## 自动检测

在一般情况下，可靠的自动检测不可行。启发式方法可能有用。

## 相关指南

- MITRE CWE：CWE-374。将可变对象传递给不可信方法
- CWE-375。将可变对象返回给不可信调用者
- Java 编程语言安全编码指南，第 3.0 版：指南 2-3。为可变类支持复制功能

## 参考文献

- [API 2006] 方法 clone()
- [Bloch 2008] 条目 39。在需要时创建防御性副本；条目 11。谨慎重写 clone
- [Security 2006]

## OBJ05-J. 在返回引用前防御性复制私有可变类成员

返回类内部可变成员的引用既会破坏封装性，又会提供损坏类内部状态的机会（无论是意外还是恶意），从而危及应用程序的安全。因此，程序不得返回内部可变类的引用。

返回可变内部状态防御性副本的引用，可确保调用者无法修改原始内部状态，尽管副本仍然是可变的。

## 不合规代码示例

此不合规代码示例显示了一个 getDate() 访问器方法，它返回私有 Date 对象的唯一实例。

```
class MutableClass {
    private Date d;

    public MutableClass() {
        d = new Date();
    }

    public Date getDate() {
        return d;
    }
}
```

不可信调用者可以操纵私有 Date 对象，因为返回引用会将内部可变组件暴露在 MutableClass 的信任边界之外。

```
public Date getDate() {
    return (Date) d.clone();
}
```

请注意，在构造函数执行期间执行防御性副本时，如果类可能被不可信代码子类化，则必须避免使用 clone() 方法。此限制防止执行恶意构建的 clone() 方法重写。有关更多详细信息，请参见规则 OBJ07-J。

具有公共 setter 方法（即旨在更改类字段的方法）的类必须遵循规则 OBJ06-J 中的相关建议。请注意，setter 方法可以（并且通常应该）在设置内部字段之前执行输入验证和清理。

