

## 清单 10.6

```java
/********************************************************************
// Executive.java         Author: Lewis/Loftus
// Represents an executive staff member, who can earn a bonus.
/********************************************************************/

public class Executive extends Employee
{
   private double bonus;

   //--------------------------------------------------------------
   // Constructor: Sets up this executive with the specified
   // information.
   //--------------------------------------------------------------
   public Executive (String eName, String eAddress, String ePhone,
                     String socSecNumber, double rate)
   {
      super (eName, eAddress, ePhone, socSecNumber, rate);
      bonus = 0; // bonus has yet to be awarded
   }

   //--------------------------------------------------------------
   // Awards the specified bonus to this executive.
   //--------------------------------------------------------------
   public void awardBonus (double execBonus)
   {
      bonus = execBonus;
   }

   //--------------------------------------------------------------
   // Computes and returns the pay for an executive, which is the
   // regular employee payment plus a one-time bonus.
   //--------------------------------------------------------------
   public double pay()
   {
      double payment = super.pay() + bonus;
      bonus = 0;
      return payment;
   }
}
```

## 清单 10.7

```java
// ********************************************************
//  Hourly.java       Author: Lewis/Loftus
//                      Represents an employee that gets paid by the hour.
// ********************************************************

public class Hourly extends Employee
{
   private int hoursWorked;

   //-----------------------------------------------------------------
   //  Constructor: Sets up this hourly employee using the specified
   //  information.
   //-----------------------------------------------------------------
   public Hourly (String eName, String eAddress, String ePhone,
                  String socSecNumber, double rate)
   {
      super (eName, eAddress, ePhone, socSecNumber, rate);

      hoursWorked = 0;
   }

   //-----------------------------------------------------------------
   //  Adds the specified number of hours to this employee's
   //  accumulated hours.
   //-----------------------------------------------------------------
   public void addHours (int moreHours)
   {
      hoursWorked += moreHours;
   }

   //-----------------------------------------------------------------
   //  Computes and returns the pay for this hourly employee.
   //-----------------------------------------------------------------
   public double pay()
   {
      double payment = payRate * hoursWorked;

      hoursWorked = 0;

      return payment;
   }
}
```

### 清单 10.7 续

```java
// Returns information about this hourly employee as a string.
public String toString()
{
   String result = super.toString();
   result += "\nCurrent hours: " + hoursWorked;
   return result;
}
```

## 自测题（答案见附录 N）

- SR 10.3 继承如何支持多态？
- SR 10.4 假设类 MusicPlayer 是类 CDPlayer 的父类。以下语句序列是否合法？请解释。

```java
MusicPlayer mplayer = new MusicPlayer();
CDPlayer cdplayer = new CDPlayer();
mplayer = cdplayer;
```

- SR 10.5 假设类 MusicPlayer 是类 CDPlayer 的父类。以下语句序列是否合法？请解释。

```java
MusicPlayer mplayer = new MusicPlayer();
CDPlayer cdplayer = new CDPlayer();
cdplayer = mplayer;
```

- SR 10.6 重写与多态有何关系？
- SR 10.7 为什么在 Firm 示例中 StaffMember 类被声明为抽象类？
- SR 10.8 鉴于 pay 方法在 StaffMember 类中是抽象的且在该层级没有方法体，为什么还要在该类中声明它？
- SR 10.9 Staff 类的 payday 方法中的以下行调用了哪个 pay 方法？

```java
amount = staffList[count].pay();
```

## 10.3 通过接口实现多态

> 关键概念
> 接口名称可用于声明对象引用变量。

现在让我们来看看如何使用接口创建多态引用。如前面多次所见，类名可用于声明对象引用变量的类型。同样，接口名称也可用作引用变量的类型。接口引用变量可用于引用实现该接口的任何类的任何对象。

假设我们按如下方式声明一个名为 Speaker 的接口：

```java
public interface Speaker
{
   public void speak();
   public void announce (String str);
}
```

现在，接口名称 Speaker 可用于声明对象引用变量：

```java
Speaker current;
```

> 关键概念
> 接口引用可以引用实现该接口的任何类的任何对象。

引用变量 current 可用于引用实现 Speaker 接口的任何类的任何对象。例如，如果我们定义一个名为 Philosopher 的类，使其实现 Speaker 接口，则可以按如下方式将 Philosopher 对象赋值给 Speaker 引用：

```java
current = new Philosopher();
```

此赋值有效，因为 Philosopher 是一种 Speaker。从这个意义上说，类与其接口之间的关系与子类与其父类之间的关系相同。这是一种 is-a 关系。而这种关系构成了多态的基础。

接口引用的灵活性使我们能够创建多态引用。如前面在本章中所见，使用继承，我们可以创建一个多态引用，它可以引用一组对象中的任意一个，只要它们通过继承相关联。使用接口，我们可以在实现同一接口的对象之间创建类似的多态引用。

例如，如果我们创建一个名为 Dog 的类，它也实现 Speaker 接口，那么它也可以赋值给 Speaker 引用变量。事实上，同一个引用变量在某一时刻可以引用 Philosopher 对象，随后又可以引用 Dog 对象。以下代码行说明了这一点：

```java
Speaker guest;
guest = new Philosopher();
guest.speak();
guest = new Dog();
guest.speak();
```

在此代码中，第一次调用 speak 方法时，它会调用 Philosopher 类中定义的 speak 方法。第二次调用时，它会调用 Dog 类的 speak 方法。与通过继承实现的多态引用一样，决定调用哪个方法的不是引用的类型，而是引用在调用时刻所指向对象的类型。

请注意，当使用接口引用变量时，我们只能调用接口中定义的方法，即使它所引用的对象具有其他可以响应的方法。例如，假设 Philosopher 类还定义了一个名为 pontificate 的公共方法。以下代码的第二行会生成编译器错误，尽管该对象实际上可以响应 pontificate 方法：

```java
Speaker special = new Philosopher();
special.pontificate(); // generates a compiler error
```

问题在于编译器只能确定该对象是一个 Speaker，因此只能保证该对象可以响应 speak 和 announce 方法。因为引用变量 special 可能引用一个 Dog 对象（它不能 pontificate），所以不允许该调用。如果我们知道在特定情况下这样的调用是有效的，我们可以将对象强制转换为适当的引用，以便编译器接受，如下所示：

```java
((Philosopher)special).pontificate();
```

与基于继承的多态引用一样，接口名称可用作方法参数的类型。在这种情况下，实现该接口的任何类的任何对象都可以传入该方法。例如，以下方法将 Speaker 对象作为参数。因此，Dog 对象和 Philosopher 对象都可以在不同的调用中传入它：

```java
public void sayIt (Speaker current)
{
    current.speak();
}
```

![](img/1efaab5d34a978460f04ec9facb45c1a_527_0.png)

