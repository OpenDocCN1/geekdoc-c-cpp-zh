

注意：这些方法中几乎有一半（notify、notifyAll 和三个 wait 方法）与线程相关。关于这五个方法的完整信息，请参见第 V 卷第 1 章。以下是其余六个方法的概述：

- **clone**：此方法通常用于创建对象的副本，在自定义类中重写它也并不罕见。我将在本章后面的“clone 方法”一节中详细介绍此方法。

- **equals**：此方法通常用于比较对象。任何表示可与另一个对象比较的对象的类都应重写此方法。有关更多信息，请转到本章后面的“equals 方法”一节。

- **finalize**：当垃圾回收器意识到对象不再被使用并可以被丢弃时，会调用此方法。此方法的意图是让你创建能够自行清理的对象，即在丢弃之前关闭打开的文件并执行其他清理任务。但由于 Java 垃圾回收器的工作方式，无法保证 finalize 方法一定会被实际调用。因此，此方法并不常用。

- **getClass**：此方法有时与 Class 类一起使用，我将在本章后面的“Class 类”一节中介绍该类。

- **hashCode**：每个 Java 对象都有一个 *哈希码*，它是类的 *int* 表示形式，对某些操作很有用。在开始使用哈希表之前，此方法并不十分重要——哈希表是一项相当高级的技术，最好留给那些胸前插着笔、眼镜用胶带缠着的人去处理。

- **toString**：此方法是 Java 中最常用的方法之一。我将在本章后面的“toString 方法”一节中介绍它。

## 原始类型不是对象

需要注意的是，int 和 double 等原始类型不是对象。因此，它们不继承 Object 类，也无法访问上一节中列出的方法。

因此，以下代码无法运行：

```
int x = 50;
String s = x.toString(); // error: won’t compile
```

如果确实想以这种方式将 int 转换为字符串，可以使用 Integer 等包装类根据值创建对象，然后调用其 toString 方法：

```
String s = new Integer(x).toString(); // OK
```

每个包装类还定义了一个静态 toString 方法，你可以这样使用：

```
String s = Integer.toString(x);
```

有时，使用允许在字符串连接表达式中使用原始类型的编译器快捷方式会更简单：

```
String s = "" + x;
```

这里，int 变量 x 与空字符串连接。

这一切的要点是，原始类型不是对象，因此它们不从 Object 继承任何内容。如果你想将原始值视为对象，可以使用该原始类型的包装类（如我在第 II 卷第 2 章中所述）。

## toString 方法

toString 方法返回对象的 String 表示形式。默认情况下，toString 方法返回对象的类名加上其哈希码。在接下来的章节中，我将向你展示如何使用 toString 方法，以及如何在自己的类中重写它以创建更有用的字符串。

## 使用 toString

下面是一个使用 toString 方法的简单程序：

```
public class TestToString
{
   public static void main(String[] args)
   {
      Employee emp = new Employee("Martinez",
         "Anthony");
      System.out.println(emp.toString());
   }
}

class Employee
{
   private String lastName;
   private String firstName;

   public Employee(String lastName, String firstName)
   {
      this.lastName = lastName;
      this.firstName = firstName;
   }
}
```

此代码创建一个新的 Employee 对象；然后将其 toString 方法的结果打印到控制台。运行此程序时，控制台上会打印以下行：

Employee@82ba41

> 注意：哈希码（在此例中为 82ba41）在你的系统上无疑会有所不同。

事实证明，在此示例中，显式调用 toString 并非真正必要。我同样可以将 main 方法的第二行写成这样：

```
System.out.println(emp);
```

这是因为 println 方法会自动调用你传递给它的任何对象的 toString 方法。

## 重写 toString

在大多数情况下，toString 的默认实现并不十分有用。例如，通过查看 Employee 对象的哈希码，你并不能真正了解该对象。如果 toString 方法返回对象中的实际数据（例如员工姓名），岂不是更好？

为此，你必须在自己的类中重写 toString 方法。事实上，Java 面向对象编程的基本准则之一就是始终重写 toString。下面是一个重写 toString 的 Employee 类的简单程序：

```
public class TestToString
{
   public static void main(String[] args)
   {
      Employee emp = new Employee("Martinez",
         "Anthony");
      System.out.println(emp.toString());
   }
}

class Employee
{
   private String lastName;
   private String firstName;

   public Employee(String lastName, String firstName)
   {
      this.lastName = lastName;
      this.firstName = firstName;
   }
}
```

```
public String toString()
{
   return "Employee["
      + this.firstName + " "
      + this.lastName + "]";
}
```

运行此程序时，控制台上会显示以下行：

Employee[Anthony Martinez]

请注意，输出由类名后跟方括号中的一些对象数据组成。此约定在 Java 编程中很常见。

![](img/a7a3ea72276c112c1453bb006c12f3e8_326_0.png)

前面示例的唯一问题是类名被硬编码到 toString 方法中了。你可以使用 getClass 方法在运行时获取实际的类名：

```
public String toString()
{
   return this.getClass().getName() + "["
      + this.firstName + " "
      + this.lastName + "]";
}
```

在此，getClass 方法返回一个表示当前对象类的 Class 对象。然后使用 Class 对象的 getName 方法获取实际的类名。（你将在本章后面了解更多关于 Class 对象的信息。）

## equals 方法

测试对象是否相等是任何面向对象编程语言的基本任务之一。不幸的是，Java 在这方面并不擅长。请看这个程序：

```
public class TestEquality1
{
   public static void main(String[] args)
   {
      Employee emp1 = new Employee(
         "Martinez", "Anthony");
      Employee emp2 = new Employee(
         "Martinez", "Anthony");
      if (emp1 == emp2)
         System.out.println(
            "These are the same.");
      else
         System.out.println(
            "These are different employees.");
   }
}
```

```
class Employee
{
   private String lastName;
   private String firstName;
   public Employee(String lastName, String firstName)
   {
      this.lastName = lastName;
      this.firstName = firstName;
   }
}
```

在此，main 方法创建两个数据相同的 Employee 对象，然后对其进行比较。不幸的是，比较结果为 false。尽管 Employee 对象的数据相同，但它们不被视为相等，因为相等运算符（==）比较的是对象引用，而不是对象所包含的数据。因此，只有当 emp1 和 emp2 都引用 Employee 类的同一个实例时，比较结果才为 true。

如果你希望当对象包含相同数据时它们被视为相等，则需要做两件事：

- 使用 equals 方法而不是相等运算符来比较它们。
- 在你的类中重写 equals 方法，以根据对象的数据来比较对象。

接下来的章节将介绍这两个步骤。

## 使用 equals

要使用 equals 方法而不是相等运算符来测试对象，只需将比较表达式重写如下：

```
if (emp1.equals(emp2))
   System.out.println("These employees are the same.");
else
   System.out.println("These are different employees.");
```

在此，使用 emp1 的 equals 方法将 emp1 与 emp2 进行比较。

默认情况下，equals 方法返回与相等运算符相同的结果。因此，仅将 == 替换为 equals 方法没有任何效果，除非你还重写 equals 方法，如下一节所述。

