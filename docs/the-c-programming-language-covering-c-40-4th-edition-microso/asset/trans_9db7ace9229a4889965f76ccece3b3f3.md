

## 示例

```
public class Point {
    public int X { get; set; } // Automatically implemented
    public int Y { get; set; } // Automatically implemented
}
```

is equivalent to the following declaration:

```
public class Point {
    private int x;
    private int y;
    public int X { get { return x; } set { x = value; } }
    public int Y { get { return y; } set { y = value; } }
}
```

Because the backing field is inaccessible, it can be read and written only through the property accessors, even within the containing type. This means that automatically implemented read-only or write-only properties do not make sense and, therefore, are disallowed. It is possible to set the access level of each accessor differently. Thus the effect of a read-only property with a private backing field can be mimicked like this:

```
public class ReadOnlyPoint {
    public int X { get; private set; }
    public int Y { get; private set; }
    public ReadOnlyPoint(int x, int y) { X = x; Y = y; }
}
```

> **比尔·瓦格纳** 虽然属性是只读的，但底层支持存储不是。ReadOnlyPoint 内部的代码不必遵守不可变性规则。

> **乔恩·斯凯特** 虽然这种行为对其他类型模拟了只读属性的效果，但它与属性（或实际上支持字段）真正只读并不相同。我欢迎能够指定只读属性的功能，或许可以采用这种形式：
> public int X { get; readonly set; }
> 
> 这段代码将生成一个只读字段；set 访问器的使用仅允许在构造函数中，在那里它将被编译为对支持字段的直接写入。遗憾的是，创建真正不可变的类型目前比创建可变类型更为冗长。

> **彼得·塞斯托夫** 自动实现的属性很棒，因为属性可以用于对象初始化器（§7.6.10.2）。对象初始化器特别适用于坐标对和三元组、复数以及类似项目——即结构值。然而，总的来说，我们更倾向于结构具有不可变字段，因为它们在赋值和参数传递期间会被复制。出于这个原因，我衷心支持乔恩关于为带有自动实现访问器的只读字段提供简洁表示法的愿望，前提是 set 访问器可以在构造函数和对象初始化器中使用。

This restriction also means that definite assignment of struct types with auto-implemented properties can be achieved only using the standard constructor of the struct, since assigning to the property itself requires the struct to be definitely assigned. This means that user-defined constructors must call the default constructor.

## 10.7.4 可访问性

If an accessor has an accessor-modifier, the accessibility domain (§3.5.2) of the accessor is determined using the declared accessibility of the accessor-modifier. If an accessor does not have an accessor-modifier, the accessibility domain of the accessor is determined from the declared accessibility of the property or indexer.

The presence of an accessor-modifier never affects member lookup (§7.3) or overload resolution (§7.5.3). The modifiers on the property or indexer always determine which property or indexer is bound, regardless of the context of the access.

Once a particular property or indexer has been selected, the accessibility domains of the specific accessors involved are used to determine whether that usage is valid:

- If the usage is as a value (§7.1.1), the get accessor must exist and be accessible.
- If the usage is as the target of a simple assignment (§7.17.1), the set accessor must exist and be accessible.
- If the usage is as the target of compound assignment (§7.17.2) or as the target of the ++ or -- operators (§7.5.9, §7.6.5), both the get accessor and the set accessor must exist and be accessible.

In the following example, the property A.Text is hidden by the property B.Text, even in contexts where only the set accessor is called. In contrast, the property B.Count is not accessible to class M, so the accessible property A.Count is used instead.

```
class A
{
    public string Text {
        get { return "hello"; }
        set { }
    }

    public int Count {
        get { return 5; }
        set { }
    }
}
class B: A
{
    private string text = "goodbye";
    private int count = 0;

    new public string Text {
        get { return text; }
        protected set { text = value; }
    }

    new protected int Count {
        get { return count; }
        set { count = value; }
    }
}
```

```
class M
{
    static void Main() {
        B b = new B();
        b.Count = 12;     // Calls A.Count set accessor
        int i = b.Count;  // Calls A.Count get accessor
        b.Text = "howdy"; // Error: B.Text set accessor is not accessible
        string s = b.Text; // Calls B.Text get accessor
    }
}
```

An accessor that is used to implement an interface may not have an accessor-modifier. If only one accessor is used to implement an interface, the other accessor may be declared with an accessor-modifier:

```
public interface I
{
    string Prop { get; }
}
public class C: I
{
    public string Prop {   // Must not have a modifier here
        get { return "April"; } // Okay, because I.Prop has no set accessor
        internal set {...}     // Okay, because I.Prop has no set accessor
    }
}
```

## 10.7.5 虚、密封、重写和抽象访问器

A virtual property declaration specifies that the accessors of the property are virtual. The virtual modifier applies to both accessors of a read-write property—it is not possible for only one accessor of a read-write property to be virtual.

An abstract property declaration specifies that the accessors of the property are virtual, but does not provide an actual implementation of the accessors. Instead, non-abstract derived classes are required to provide their own implementation for the accessors by overriding the property. Because an accessor for an abstract property declaration provides no actual implementation, its accessor-body simply consists of a semicolon.

A property declaration that includes both the abstract and override modifiers specifies that the property is abstract and overrides a base property. The accessors of such a property are also abstract.

Abstract property declarations are permitted only in abstract classes (§10.1.1.1). The accessors of an inherited virtual property can be overridden in a derived class by including a property declaration that specifies an override directive. This is known as an overriding property declaration. An overriding property declaration does not declare a new property. Instead, it simply specializes the implementations of the accessors of an existing virtual property.

An overriding property declaration must specify the exact same accessibility modifiers, type, and name as the inherited property. If the inherited property has only a single accessor (i.e., if the inherited property is read-only or write-only), the overriding property must include only that accessor. If the inherited property includes both accessors (i.e., if the inherited property is read-write), the overriding property can include either a single accessor or both accessors.

An overriding property declaration may include the sealed modifier. Use of this modifier prevents a derived class from further overriding the property. The accessors of a sealed property are also sealed.

Except for differences in declaration and invocation syntax, virtual, sealed, override, and abstract accessors behave exactly like virtual, sealed, override, and abstract methods. Specifically, the rules described in §10.6.3, §10.6.4, §10.6.5, and §10.6.6 apply as if accessors were methods of a corresponding form:

- A get accessor corresponds to a parameterless method with a return value of the property type and the same modifiers as the containing property.
- A set accessor corresponds to a method with a single value parameter of the property type, a void return type, and the same modifiers as the containing property.

