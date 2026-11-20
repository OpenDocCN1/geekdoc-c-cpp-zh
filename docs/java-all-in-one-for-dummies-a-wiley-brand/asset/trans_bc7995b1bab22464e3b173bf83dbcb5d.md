

- 其他类和接口：一个类可以包含另一个类，后者被称为 *内部类* 或 *嵌套类*。类也可以包含接口。（有关内部类的更多信息，请参见第 III 卷第 7 章。有关接口的信息，请参阅第 III 卷第 5 章。）

与某些编程语言不同，Java 不关心类主体中项目出现的顺序。不过，在类中放置内容时保持顺序一致是个好主意。这样你就知道在哪里可以找到它们。我通常将所有字段一起放在类的开头，然后是构造函数，最后是方法。如果类包含初始化块，我将它们放在所初始化的字段附近。如果类包含内部类，我通常将它们放在使用它们的方法之后。

有些程序员喜欢将字段放在类的末尾而不是开头。只要能让你开心，我都没问题。

类中包含的字段、方法、类和接口称为该类的 *成员*。构造函数和初始化块不被视为成员，原因过于技术化，在此不便详细说明。（你可以在第 III 卷第 3 章中找到解释。）

## 查看类的位置

public 类必须写在与类名同名、扩展名为 java 的源文件中。例如，名为 Greeter 的 public 类必须放在名为 Greeter.java 的文件中。

因此，你不能在同一文件中放置两个 public 类。以下源文件（名为 DiceGame.java）无法编译：

```
public class DiceGame
{
   public static void main(String[] args)
   {
      Dice d = new Dice();
      d.roll();
   }
}

public class Dice
{
   public void roll()
   {
      // code that rolls the dice goes here
   }
}
```

编译器会报错，指出 Dice 是 public 类，必须在名为 Dice.java 的文件中声明。

这个问题有两种解决方案。第一种是从 Dice 类中删除 public 关键字：

```java
public class DiceGame
{
    public static void main(String[] args)
    {
        Dice d = new Dice();
        d.roll();
    }
}

class Dice
{
    public void roll()
    {
        // code that rolls the dice goes here
    }
}
```

编译器很乐意接受这个程序。

*内部类* 是在另一个类的主体中定义且仅可从该类内部访问的类。（有关内部类的更多信息，请参见第 III 卷第 7 章。）

当你在单个源文件中编写多个类时，Java 仍会为每个类创建单独的类文件。因此，当你编译 DiceGame.java 文件时，Java 编译器会创建两个类文件：DiceGame.class 和 Dice.class。

从类中删除 public 关键字对于相对较小的程序是可以接受的，但其局限性在于 Dice 类仅可供 DiceGame.java 文件中定义的类使用。如果你希望 Dice 类更广泛地可用，请选择第二种方案：将其连同 public 关键字一起放在名为 Dice.java 的单独文件中。

如果你要创建一个包含多个 public 类的应用程序，请为该应用程序创建一个单独的文件夹。然后将应用程序的所有类文件保存到此文件夹中。如果将类文件放在同一文件夹中，Java 编译器可以找到它们。如果将它们放在不同的文件夹中，你可能需要调整 ClassPath 环境变量，以帮助编译器找到这些类。

## 使用成员

类的成员是类主体中定义的字段和方法。（从技术上讲，在类中定义的类和接口也是成员。不过，我不会在本章讨论它们，所以你现在可以忽略它们。）

以下部分介绍在类中使用字段和方法的基础知识。

## 理解字段

字段是定义在类主体中、在类的任何方法之外的变量。字段（也称为类变量）可供类的所有方法使用。此外，如果字段指定了 public 关键字，则该字段在类外部可见。如果你不希望字段在类外部可见，请改用 private 关键字。

字段的定义与任何其他 Java 变量相同，但可以带有指定字段是 public 还是 private 的修饰符。以下是 public 字段声明的示例：

```
public int trajectory = 0;
public String name;
public Player player;
```

要创建 private 字段，请指定 private 而不是 public：

```
private int x_position = 0;
private int y_position = 0;
private String error_message = "";
```

字段也可以声明为 final：

```
public final int MAX_SCORE = 1000;
```

final 字段的值在初始化后不能更改。

注意：用全大写字母拼写 final 字段名称是惯例（但不是强制要求）。

## 理解方法

你可以使用我在第 II 卷第 7 章中描述的相同技术为类定义方法。要声明可供类用户使用的方法，请在方法声明中添加 public 关键字：

```
public boolean isActive()
{
    return this.isActive;
}
```

要创建可在类内部使用但对类外部不可见的 private 方法，请使用 `private` 关键字：

```
private void calculateLunarTrajectory()
{
    // code to get the calculated lunar trajectory
}
```

## 理解可见性

在前面的部分中，我提到字段和方法都可以使用 `public` 或 `private` 关键字来指示字段或方法是否可以从类外部访问。这称为字段或方法的可见性。

所有具有 `public` 访问权限的成员的组合有时被称为你类的 `public interface`。这些成员是其他对象与由你的类创建的对象进行通信的唯一手段。因此，请仔细考虑你的类声明哪些 public 字段和方法。

术语 `expose` 有时用于指代创建 public 字段和方法。例如，如果一个类有一个名为 `isActive` 的 public 方法，你可以说该类公开了 `isActive` 方法。这仅意味着该方法可供其他类使用。

![](img/a7a3ea72276c112c1453bb006c12f3e8_263_0.png)

你可以在类内部使用 private 字段和方法——但不能从其他类使用。private 字段和方法提供可能对类的运行至关重要但不应向外部暴露的实现细节。private 字段和方法有时被称为 `internal members`，因为它们仅可从类内部访问。

## 使用 Getter 和 Setter

面向对象编程的基本目标之一是将类的实现细节隐藏在类内部，同时仔细控制向外部暴露类的哪些方面。作为一般规则，你应该避免创建 public 字段。相反，你可以将所有字段设为 private。然后，你可以通过向类添加称为访问器的特殊方法，有选择地授予对这些字段所包含数据的访问权限。

访问器有两种类型。`get accessor`（也称为 `getter`）是检索字段值的方法，而 `set accessor`（`setter`）是设置字段值的方法。这些方法通常分别命名为 `getFieldName` 和 `setFieldName`。例如，如果字段名为 `count`，则 getter 和 setter 方法分别命名为 `getCount` 和 `setCount`。

以下是一个使用名为 Health 的 private 字段来指示游戏程序中玩家健康值的类：

```
public class Player
{
   private int health;
   public int getHealth()
   {
      return health;
   }

   public void setHealth(int h)
   {
      health = h;
   }
}
```

这里 health 字段本身被声明为 private，因此无法直接访问。相反，它只能通过 getHealth 和 setHealth 方法访问。

使用访问器而非简单的 public 字段来创建类有几个好处：

- 通过提供 get accessor 但不提供 set accessor，可以创建只读属性。然后其他类可以检索属性值——但无法更改它。

- 你不必将属性值存储在 private 字段中，而是可以在每次调用 get accessor 方法时计算它。假设你有一个名为 Order 的类，其中包含名为 unitPrice 和 quantityOrdered 的字段。该类可能还包含一个如下所示的 getOrderTotal 方法：

```
public double getOrderTotal()
{
   return unitPrice * quantityOrdered;
}
```

在这里，get accessor 不返回类字段的值，而是计算要返回的值。

- 你可以通过在属性 set accessor 中验证数据来保护类免受错误数据的影响，并要么忽略无效数据，要么在向方法传递无效数据时抛出异常。假设你有一个针对名为 Health 的 int 属性的 set accessor，其值范围为 0 到 100。以下是一个防止 Health 属性被设置为错误值的 set accessor：

```
public void setHealth(int h)
{
   if (h < 0)
```

