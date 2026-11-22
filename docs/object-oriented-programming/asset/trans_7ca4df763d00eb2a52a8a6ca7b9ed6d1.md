

在图 9 中，超类的公共成员已成功访问并显示消息。您的姓名是：User。

如果将 String name 的修饰符从 public 改为 private，则代码也会随之更改，如清单 8 所示：

### 清单 8：MySubPublic 类

```
class MySuperPublic {
private String name = "User";
}
class MySubPublic extends MySuperPublic
{
public void displayName()
{
System.out.println("Your name is :" + name);
}
}
public class Pri_inh
{
public static void main(String[] args)
{
MySubPublic c = new MySubPublic();
c.displayName();
}
}
```

在清单 8 中，name 变量的访问修饰符被声明为 private。编译 Pri_inh 类时会显示一条错误消息，如图 10 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_23_0.png)

### 图 10：继承私有成员时显示错误消息

预计现在您已熟悉使用访问说明符来控制类成员的可访问性。让我们在下一节中探讨继承的概念。

## 1.3 理解继承

继承通过继承超类的属性，便于从超类创建子类。子类与超类之间的关系形成一个层次结构，可以以图形方式表示。例如，Animal、Mammal、Cat 和 TabbyCat 类之间的继承关系形成一个继承层次结构，如图 11 所示：

![](img/f9857ae7ef08568f471b41c07cb64954_24_0.png)

### 图 11：表示继承层次结构

在图 11 中，TabbyCat 类的继承层次结构表示为从 Cat 类派生。此外，Mammal 类是 Cat 类的超类，也是 Animal 类的子类。

在 Java 中，继承是通过扩展类并在其子类中添加字段和方法来实现的。让我们考虑两个类，类 A 和类 B，其中类 B 是通过扩展类 A 形成的。在这种情况下，类 B 称为子类，类 A 称为超类。通常，子类继承超类的结构和行为，但子类也可以添加自己的成员。图 12 显示了子类和超类之间的关系：

![](img/f9857ae7ef08568f471b41c07cb64954_24_1.png)

### 图 12：从类 A 继承的类 B

图 12 表示子类和超类之间的关系。指向类 A 的箭头表示类 B 是从类 A 派生的。

从编程角度，派生类是通过使用 extends 关键字创建的。以下代码片段显示如何声明基类 A 和派生类 B：

```
class A
{
//members of class A
}
class B extends A
{
// members of class B
}
```

在前面的代码片段中，派生类 B 是通过使用 extends 关键字扩展自类 A 的。

继承是 OOP 的一项重要特性，有助于改进代码结构并增强编程灵活性。继承的一项关键优势是它允许代码被重用。这种代码可重用性确保程序只需编写一次，经过少量修改即可多次使用。该特性使程序员免于反复编写相同的代码，从而节省时间和精力。

继承还有助于代码的改进，它允许您通过修改子类来改进超类的现有代码。例如，在方法重写的情况下，您可以在子类中实现一个与超类同名的方法。但是，子类中的方法定义不同。

继承类似于类之间的泛化与特化关系。例如，Car 超类是 Maruti 子类的泛化。此外，Maruti 子类还继承了 Car 超类中汽车共有的那些属性，例如四个车轮、刹车和发动机。图 13 显示了 Car 类和 Maruti 类之间的泛化与特化关系：

![](img/f9857ae7ef08568f471b41c07cb64954_25_0.png)

### 图 13：在类中显示泛化与特化

图 13 表示 Car 类和 Maruti 类之间的泛化-特化关系。在此图中，向上箭头表示特化，向下箭头表示泛化。

继承是对先前声明的基类的扩展。在实践中，一个类可以从多个类继承。根据类的数量和性质，继承分为以下几种形式：

- 单继承
- 层次继承
- 多级继承
- 多重继承

让我们逐一讨论这些形式。

## 实现单继承

单继承是最常见的继承类型。它只是从单个基类创建派生类。它表示超类及其子类之间的线性关系。图 14 显示了 MySuper 类和 MySub 类之间的单继承关系：

![](img/f9857ae7ef08568f471b41c07cb64954_26_0.png)

### 图 14：表示单继承

图 14 表示 MySuper 类和 MySub 类之间的单继承关系。指向 MySuper 类的箭头表示 MySub 类是一个子类，并且正在从 MySuper 类（一个超类）继承。

单继承的实现很简单，可以轻松编程。让我们考虑 MySub 类和 MySuper 类，根据继承原则，它们分别是子类和超类。清单 9 显示了 MySuper 类（您可以在光盘的 code\chapter 1 文件夹中找到 MySuper.java 文件）：

- 清单 9：显示 MySuper 类

```
class MySuper {
public void msgFromSuper() {
System.out.println("In Superclass");
}
}
```

在清单 9 中，声明了 MySuper 类，其中包含 msgFromSuper() 方法。msgFromSuper() 方法被标记为 public，以便子类可以访问它。接下来，创建了 MySub 类，它扩展了 MySuper 类并包含一个新方法 msgFromSub()。根据继承关系，MySub 类现在是子类。清单 10 显示了 MySub 类的声明（您可以在光盘的 code\chapter 1 文件夹中找到 MySub.java 文件）：

- 清单 10：演示 MySub 类

```
class MySub extends MySuper
{
public void msgFromSub(){
System.out.println("In subclass");
}
}
```

在清单 10 中，MySub 类是通过扩展 MySuper 类声明的，并且它定义了自己的方法，即 msgFromSub()。MySub 类继承其超类 MySuper 的成员。清单 11 显示了 Single_inh 类，其中包含 main() 方法并创建 MySub 类的一个实例（您可以在光盘的 code\chapter5 文件夹中找到 Single_inh.java 文件）：

### 清单 11：Single_inh 类

```
public class single_inh
{
    public static void main(String[] args)
    {
        MySub c = new MySub();
        c.msgFromSub();
        c.msgFromSuper();
    }
}
```

在清单 11 中，声明了 Single_inh 类，它通过创建子类的一个实例来访问 MySuper 超类和 MySub 子类的方法。图 15 显示了 Single_inh 类的编译和执行：

![](img/f9857ae7ef08568f471b41c07cb64954_27_0.png)

在图 15 中，调用了 MySuper 超类和 MySub 子类的方法，并相应地显示了消息。

让我们在下一小节中了解层次继承。

## 实现层次继承

下一种继承形式是层次继承，其中多个子类是从单个超类派生的。图 16 显示了超类和子类之间的层次关系：

![](img/f9857ae7ef08568f471b41c07cb64954_27_1.png)

在图 16 中，Car 类和 Aircraft 类是从 Vehicle 类派生的。因此，如图 16 所示，在 Java 中可以从单个超类继承多个子类。这称为层次继承。让我们考虑一个名为 Vehicle 的类，它带有 start() 方法。Vehicle 类有一个名为 Car 的子类，带有 drive() 方法，如清单 12 所示（您可以在光盘的 code\chapter 1 文件夹中找到 Car.java 文件）：

