

由于允许方法隐藏继承的方法，因此一个类可以包含多个具有相同签名的虚方法。这不会产生歧义问题，因为除了最派生的方法之外，其他方法都被隐藏了。在示例中

```
using System;
class A
{
    public virtual void F() { Console.WriteLine("A.F"); }
}
class B: A
{
    public override void F() { Console.WriteLine("B.F"); }
}
class C: B
{
    new public virtual void F() { Console.WriteLine("C.F"); }
}
class D: C
{
    public override void F() { Console.WriteLine("D.F"); }
}
class Test
{
    static void Main() {
        D d = new D();
        A a = d;
        B b = d;
        C c = d;
        a.F();
        b.F();
        c.F();
        d.F();
    }
}
```

C 和 D 类包含两个具有相同签名的虚方法：一个是由 A 引入的，另一个是由 C 引入的。由 C 引入的方法隐藏了从 A 继承的方法。因此，D 中的 override 声明重写了由 C 引入的方法，D 不可能重写由 A 引入的方法。该示例产生以下输出：

```
B.F
B.F
D.F
D.F
D.F
```

请注意，可以通过在未隐藏该方法的不那么派生的类型中访问 D 的实例来调用隐藏的虚方法。

## 10.6.4 Override Methods

当实例方法声明包含 override 修饰符时，该方法称为重写方法。重写方法会重写具有相同签名的继承虚方法。与虚方法声明引入新方法不同，重写方法声明通过为该方法提供新实现来特化现有的继承虚方法。

被 override 声明重写的方法称为被重写的基方法。对于在类 C 中声明的重写方法 M，被重写的基方法是通过检查 C 的每个基类类型来确定的，从 C 的直接基类类型开始，继续检查每个后续的直接基类类型，直到在给定的基类类型中找到至少一个可访问的方法，该方法在进行类型参数替换后与 M 具有相同的签名。为了定位被重写的基方法，如果方法是 public、protected、protected internal，或者是 internal 且在与 C 相同的程序中声明，则该方法被视为可访问。

对于 override 声明，除非以下所有条件均为 true，否则会发生编译时错误：

- 可以按上述方式定位重写基方法。
- 恰好存在一个这样的被重写基方法。此限制仅在基类类型是构造类型且类型参数替换使两个方法的签名相同时才生效。
- 被重写的基方法是虚方法、抽象方法或重写方法。换句话说，被重写的基方法不能是静态方法或非虚方法。
- 被重写的基方法不是 sealed 方法。
- 重写方法和被重写的基方法具有相同的返回类型。
- override 声明和被重写的基方法具有相同的声明可访问性。换句话说，override 声明不能更改虚方法的可访问性。但是，如果被重写的基方法是 protected internal 且在与包含 override 方法的程序集不同的程序集中声明，则 override 方法的声明可访问性必须是 protected。
- override 声明不指定 type-parameter-constraints-clauses。相反，约束是从被重写的基方法继承的。请注意，被重写方法中的类型参数约束可能在继承的约束中被类型参数替换。这可能导致在显式指定时不合法的约束，例如值类型或 sealed 类型。

以下示例演示了重写规则如何适用于泛型类：

```
abstract class C<T>
{
    public virtual T F() {...}
    public virtual C<T> G() {...}
    public virtual void H(C<T> x) {...}
}

class D: C<string>
{
    public override string F() {...} // Okay
    public override C<string> G() {...} // Okay
    public override void H(C<T> x) {...} // Error: should be C<string>
}

class E<T,U>: C<U>
{
    public override U F() {...} // Okay
    public override C<U> G() {...} // Okay
    public override void H(C<T> x) {...} // Error: should be C<U>
}
```

override 声明可以使用 base-access (§7.6.8) 访问被重写的基方法。在示例中

```
class A
{
    int x;

    public virtual void PrintFields() {
        Console.WriteLine("x = {0}", x);
    }
}

class B: A
{
    int y;

    public override void PrintFields() {
        base.PrintFields();
        Console.WriteLine("y = {0}", y);
    }
}
```

B 中的 base.PrintFields() 调用会调用在 A 中声明的 PrintFields 方法。base-access 会禁用虚调用机制，并简单地将基方法视为非虚方法。如果 B 中的调用写成 ((A)this).PrintFields()，它将递归调用在 B 中声明的 PrintFields 方法，而不是在 A 中声明的方法，因为 PrintFields 是虚方法，而 ((A)this) 的运行时类型是 B。

只有包含 override 修饰符，方法才能重写另一个方法。在所有其他情况下，与继承方法具有相同签名的方法只是隐藏继承的方法。在示例中

```
class A
{
    public virtual void F() { }
}
class B: A
{
    public virtual void F() { }     // Warning: hiding inherited F()
}
```

B 中的 F 方法不包含 override 修饰符，因此不会重写 A 中的 F 方法。相反，B 中的 F 方法隐藏了 A 中的方法，并且会报告警告，因为声明不包含 new 修饰符。

在示例中

```
class A
{
    public virtual void F() { }
}
class B: A
{
    new private void F() { }     // Hides A.F within body of B
}
class C: B
{
    public override void F() { }     // Okay: overrides A.F
}
```

B 中的 F 方法隐藏了从 A 继承的虚 F 方法。由于 B 中的新 F 具有 private 访问权限，其作用域仅包括 B 的类体，不扩展到 C。因此，C 中的 F 声明被允许重写从 A 继承的 F。

## 10.6.5 Sealed Methods

当实例方法声明包含 sealed 修饰符时，该方法称为 sealed 方法。如果实例方法声明包含 sealed 修饰符，则还必须包含 override 修饰符。使用 sealed 修饰符可防止派生类进一步重写该方法。

在示例中

```
using System;
class A
{
    public virtual void F() {
        Console.WriteLine("A.F");
    }
    public virtual void G() {
        Console.WriteLine("A.G");
    }
}
class B: A
{
    sealed override public void F() {
        Console.WriteLine("B.F");
    }
    override public void G() {
        Console.WriteLine("B.G");
    }
}
class C: B
{
    override public void G() {
        Console.WriteLine("C.G");
    }
}
```

类 B 提供两个重写方法：一个带有 sealed 修饰符的 F 方法和一个不带的 G 方法。类 B 使用 sealed 修饰符可防止类 C 进一步重写 F。

> **克里斯·塞尔斯** 当我想要从一个类派生时，如果该类是 sealed 或其中的方法是 sealed，这会让我抓狂，因为这些限制限制了我使用该类的方式。
>
> 当我想要构建一个基类时，我希望它尽可能被锁定，以便我可以测试我想要支持的可能派生场景。我不想被困在支持某个客户所做的、我从未打算支持的疯狂事情中。
>
> 与软件设计中的所有事物一样，使用 sealed 修饰符需要权衡。除非不得不使用，否则我倾向于避免使用 sealed 关键字。如果客户搞出了疯狂的事情，嗯，这正是让事情变得有趣的地方。

