

protected readonly float g = 9.81f; // Default value
public ObjectUnderGravity(string metricOrImperialSystem)
{
    if (metricOrImperialSystem == "imperial")
    {
        this.units = "feet";
        this.g = 32.174f;
    }
}
public double Height(double vInitial, double time )
{
    return(vInitial*time + 0.5*g*time*time);
}
public string GetUnits()
{
    return (units);
}
}
class Program
{
    static void Main(string[] args)
    {
        ObjectUnderGravity obj1 = new ObjectUnderGravity("imperial");
        Console.WriteLine("The object has travelled {0} {1}", obj1.Height(30,5), obj1.GetUnits());
        ObjectUnderGravity obj2 = new ObjectUnderGravity("metric");
        Console.WriteLine("The object has travelled {0} {1}", obj2.Height(10,5), obj2.GetUnits());
        Console.ReadKey();
    }
}

| No. | Content |
|---|---|
| 105. | 我们已了解只读变量。什么是静态只读变量？静态只读变量是类变量，而只读变量属于给定类的实例。 |

## 第 25 章。接口（简介）

接口的概念在 C# 中很重要，因为它允许对实现该接口的类强制执行某些行为。本章介绍的练习是对该主题的入门。

| Question | Answer |
|---|---|
| 1. 什么是接口？ | 接口是一个“契约”（在实践中看起来像一个类），它定义了未实现的方法，任何“实现”该接口的类或结构都必须实现这些方法。接口可以由类或结构实现；事实上，任何给定的类或结构都可以实现多个接口。实现接口的要求是，实现该接口的任何类或结构都必须实现该接口的所有方法。形式上，接口被认为是实现类签订的“契约”，要求实现类的开发者在实现类中定义接口中指定的所有方法。接口不指定如何实现其方法，它只为这些方法指定一个接口。为什么使用接口？接口有助于确保实现该接口的类实现特定功能，因此这些类的任何用户都可以确信接口指定的功能存在于相关类中。例如，如果一个类实现了 IComparable 接口（该接口指定一个用于建立同类对象之间顺序的单一方法），那么任何需要对给定类的元素列表进行排序的程序都可以确信该类本身已提供对该类对象进行排序的方式。说一个类实现了一个接口。 |
| 2. 哪种类最像接口？ | 接口最像抽象类，因为接口中的方法未实现，并且在实现接口时必须实现其所有方法。 |
| 3. 给定的类/结构可以实现多少个接口？ | 没有限制。 |
| 4. 接口相对于抽象类有什么好处？ | 主要好处是给定的类可以实现多个接口，但一次只能继承自一个类，无论该类是抽象类还是其他类。 |
| 5. 接口成员的默认可访问性级别是什么？ | public |
| 6. 接口的命名约定是什么？ | 名称必须以大写 'I' 开头。 |
| 7. 编写一个类继承自另一个类并实现某些接口的基本语法声明模板。 | `<accessibility> <class name>:<parent class>,<interface>,...,<interface>` 父类名称必须位于接口名称之前。 |
| 8. | 此时，邀请读者查看本书中已使用的内置类（例如 String、List、StringBuffer 等）的官方类定义，查看与之关联的接口，并对相关接口的定义进行网络搜索。 |

### 9. 实现接口

我们定义一个名为 Alphabet 的类，如下所示：

```
public class Alphabet
{
    public char character;
    public Alphabet(char singleCharacter)
    {
        character = singleCharacter;
    }
}
```

为这个类创建一个名为 AlphabetComparer 的类，实现 IComparer 接口。

（IComparer 是一个相当简单的接口，只有一个方法。）

```
public class AlphabetComparer: IComparer
{
    int IComparer.Compare(object obj1, object obj2)
    {
        Alphabet x = (Alphabet)obj1;
        Alphabet y = (Alphabet)obj2;
        if (x.character < y.character)
            return (-1);
        if (x.character > y.character)
            return (1);
        // implied else condition next...
        return (0); // They are equal
    }
}
```

- 10. 创建若干个 Alphabet 类的实例并将其放入 ArrayList 中。使用 ArrayList 的 Sort(IComparer) 方法和实现 IComparer 接口的 AlphabetComparer 类，对 ArrayList 的内容进行排序并打印出来。（此 Sort 方法接受一个实现 IComparer 的类的实例；在我们的例子中是 AlphabetComparer 类的实例。）

```
static void Main(string[] args)
{
    Alphabet x01 = new Alphabet('X');
    Alphabet x02 = new Alphabet('A');
    Alphabet x03 = new Alphabet('P');
    ArrayList list01 = new ArrayList();
    list01.Add(x01); list01.Add(x02); list01.Add(x03);
    AlphabetComparer ac01 = new AlphabetComparer();
    list01.Sort(ac01);
    Console.WriteLine(" The list is now sorted using the comparer");
    foreach (object x in list01)
    {
        Alphabet z = (Alphabet)x;
        Console.WriteLine("{0}", z.character);
    }
    Console.ReadKey();
}
```

### 11. 接口可以实现另一个接口吗？

可以。例如，可以查看实现 IEnumerable 接口的 ICollection 接口的定义。

### 12. 编写实现另一个接口的接口声明的基本语法模板。

```
public interface <interface name>: <name of implemented interface>
```

例如 ICollection 实现 IEnumerable。ICollection 的声明如下：

```
public interface ICollection : IEnumerable
```

## 第 26 章。结构体

本章介绍了 C# 结构体的练习，结构体在某些方面与类相似，但存在显著差异。

| No. | Question | Answer |
|---|---|---|
| 1. | 什么是结构体(struct)？ | 结构体在内容上与类相似，但：
1. 它是值类型。
2. 不能从结构体继承，结构体也不能从另一个类型继承。
3. 虽然结构体可以有构造函数，但不能有析构函数。 |
| 2. | 解释在什么情况下你可能决定使用结构体而不是类。 | 结构体在以下场景中很有用：
1. 当你只需要一个数据元素，想要将相关数据项保持在一个单一包中时。例如，以下结构体可能对会议参与者有用：
struct attendee
{
public string firstName;
public string lastName;
public string registrationNumber;
}
2. 当所考虑的新类型没有发生继承的可能性时，结构体可能是一个足够使用的结构。 |
| 3. | 定义一个名为 Vehicle 的结构体，包含以下公共成员：
• make (string)
• regID (string)
• VehicleYear (ushort)
在 Main 方法中，创建该结构体的一个实例 v01 并打印其字段的值。 | using System;
namespace practiceYourCSharp
{
struct Vehicle
{
public string make;
public string regID;// RegistrationID#
public ushort VehicleYear;
}
class Program
{
static void Main(string[] args)
{
Vehicle v01 = new Vehicle();
Console.WriteLine("The Vehicle info is: make={0} regID={1}
year={2}", v01.make, v01.regID, v01.VehicleYear);
Console.ReadKey();
}
}
}
注意：输出应指示 make = null，regID = null 且 VehicleYear = 0。原因是，当你实例化结构体时，其值类型值将初始化为默认值（除非在构造函数中另行设置）。 |
| 4. | 增强前一个练习的解决方案，声明 Vehicle 结构体的一个实例 v02，不使用 new 运算符。解释为什么这是可能的。 | 在上面的 Main 方法中添加以下内容：
Vehicle v02;
之所以可能，是因为结构体是值类型。 |

