

## 风险评估

允许序列化或反序列化绕过安全管理器可能导致在未执行所需安全检查的情况下构建类。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| SER04-J | 高 | 可能 | 高 | P6 | L2 |

## 相关指南

Java编程语言安全编码指南，第3.0版，指南5-4，在类的序列化和反序列化期间复制强制执行的SecurityManager检查

## 参考文献

[Long 2005] 第2.4节，序列化

## SER05-J. 不要序列化内部类的实例

“内部类是未显式或隐式声明为static的嵌套类”[JLS 2005]。内部类（包括局部类和匿名类）的序列化容易出错。根据序列化规范[Sun 2006]：

- 在非静态上下文中声明的内部类序列化，如果包含对封闭类实例的隐含非瞬态引用，会导致其关联的外部类实例被序列化。
- Java编译器为实现内部类生成的合成字段依赖于实现，不同编译器之间可能有所不同；此类字段的差异可能会破坏兼容性，并导致默认serialVersionUID值冲突。分配给局部内部类和匿名内部类的名称也依赖于实现，不同编译器之间可能有所不同。
- 因为内部类除了编译时常量字段外不能声明静态成员，所以它们无法使用serialPersistentFields机制来指定可序列化字段。
- 因为与外部实例关联的内部类没有无参构造函数（此类内部类的构造函数隐式将封闭实例作为前置参数接受），所以它们无法实现Externalizable。Externalizable接口要求实现对象使用writeExternal()和readExternal()方法手动保存和恢复其状态。

因此，程序不得序列化内部类。

由于这些问题都不适用于静态成员类，因此允许序列化静态成员类。

## 不符合规范的代码示例

在这个不符合规范的代码示例中，当序列化内部类时，外部类中包含的字段会被序列化。

```
public class OuterSer implements Serializable {
 private int rank;
 class InnerSer implements Serializable {
 protected String name;
 //...
 }
}
```

## 符合规范的解决方案

此符合规范的解决方案中的InnerSer类故意未实现Serializable接口。

```
public class OuterSer implements Serializable {
 private int rank;
 class InnerSer {
 protected String name;
 //...
 }
}
```

## 符合规范的解决方案

可以将内部类声明为static以防止其被序列化。静态内部类也可以实现Serializable。

```
public class OuterSer implements Serializable {
 private int rank;
 static class InnerSer implements Serializable {
 protected String name;
 //...
 }
}
```

## 风险评估

内部类的序列化可能引入平台依赖性，并可能导致外部类实例的序列化。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SER05-J | 中等 | 可能 | 中等 | P12 | L1 |

## SER06-J. 在反序列化期间对私有可变组件进行防御性副本

每个带有私有可变实例变量的可序列化类都必须在readObject()方法中对其进行防御性副本。攻击者可以篡改此类类的序列化形式，向字节流追加额外引用。反序列化时，此字节流可能允许创建一个类实例，其内部变量引用由攻击者控制。因此，该类实例可以发生变异并违反其类不变式。

此规则是规则OBJ06-J的一个实例，该规则适用于构造函数和其他接受不可信可变参数的方法。此规则将相同的原则应用于反序列化的可变字段。

## 不符合规范的代码示例

这个不符合规范的代码示例未能对可变Date对象date进行防御性副本。攻击者可能能够创建MutableSer的实例，其date对象包含Date的恶意子类，其方法可以执行攻击者指定的操作。任何依赖于子对象不可变性的代码都易受攻击。

```
class MutableSer implements Serializable {
    private static final Date epoch = new Date(0);
    private Date date = null; // Mutable component

    public MutableSer(Date d) {
        // Constructor performs defensive copying
        date = new Date(d.getTime());
    }

    private void readObject(ObjectInputStream ois)
        throws IOException, ClassNotFoundException {
        ois.defaultReadObject();
        // Perform validation if necessary
    }
}
```

## 符合规范的解决方案

此符合规范的解决方案在readObject()方法中创建可变Date对象date的防御性副本。请注意使用逐字段输入和对传入字段进行验证。此外，请注意此符合规范的解决方案不足以保护敏感数据（有关更多信息，请参见规则SER03-J）。

```
private void readObject(ObjectInputStream ois)
throws IOException, ClassNotFoundException {
ObjectInputStream.GetFields fields = ois.readFields();
Date inDate = (Date) fields.getField("date", epoch);
// Defensively copy the mutable component
date = new Date(inDate.getTime());
// Perform validation if necessary
}
```

没有必要复制不可变子对象。此外，避免使用子对象的clone()方法，因为当子对象的类不是final时它可以被重写，并且只生成浅表副本。子对象本身的引用必须是非final的，以便可以进行防御性复制。也不建议将writeUnshared()和readUnshared()方法用作替代方案[Bloch 2008]。

## 风险评估

在反序列化期间未能对可变组件进行防御性复制可能会违反对象的不可变性契约。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| SER06-J | 低 | 可能 | 中等 | P4 | L3 |

## 相关指南

MITRE CWE CWE-502. 不可信数据的反序列化

## 参考文献

- [API 2006]
- [Bloch 2008] 第76条。以防御性方式编写readObject方法
- [Sun 2006] 序列化规范，A.6，保护未共享的反序列化对象

## SER07-J. 不要对实现定义的不变式使用默认序列化形式

序列化可能被恶意使用，例如，违反类的预期不变式。反序列化等同于对象构造；因此，在对象构造期间强制执行的所有不变式也必须在反序列化期间强制执行。默认序列化形式缺乏对类不变式的任何强制执行；因此，程序不得对任何具有实现定义不变式的类使用默认序列化形式。

反序列化过程在不调用类的任何构造函数的情况下创建类的新实例。因此，构造函数中的任何输入验证检查都会被绕过。此外，瞬态字段和静态字段可能无法反映其真实值，因为这些字段在序列化过程中被绕过，因此无法从对象流中恢复。结果，任何具有瞬态字段或在其构造函数中执行验证检查的类，在反序列化时也必须执行类似的验证检查。

验证反序列化的对象可以确定对象状态在定义的范围内，并确保所有瞬态字段和静态字段具有其默认安全值。但是，声明为final且包含常量值的字段在反序列化后将包含正确值而不是默认值。例如，字段private transient final n = 42在反序列化后的值将是42而不是0。反序列化为所有其他情况生成默认值。

## 不符合规范的代码示例（单例）

在这个不符合规范的代码示例[Bloch 2005a]中，具有单例语义的类使用默认序列化形式，该形式未能强制执行任何实现定义的不变式。因此，恶意代码可以创建第二个实例，尽管该类应该只有一个实例。出于本示例的目的，我们假设该类仅包含非敏感数据。

```
public class NumberData extends Number {
 // ...implement abstract Number methods, like Number.doubleValue()...

 private static final NumberData INSTANCE = new NumberData();
 public static NumberData getInstance() {
 return INSTANCE;
 }
}
