

日期。参数所引用的对象被赋给 Employee 对象的实例变量。当调用 Employee 的 toString 方法时，它将返回一个包含员工姓名和两个 Date 对象的字符串表示形式的 String。这些 String 中的每一个都是通过对 Date 类的 toString 方法进行隐式调用获得的。

```java
// Fig. 8.8: Employee.java
// Employee class with references to other objects.
public class Employee {
   private String firstName;
   private String lastName;
   private Date birthDate;
   private Date hireDate;

   // constructor to initialize name, birth date and hire date
   public Employee(String firstName, String lastName, Date birthDate,
      Date hireDate) {
      this.firstName = firstName;
      this.lastName = lastName;
      this.birthDate = birthDate;
      this.hireDate = hireDate;
   }

   // convert Employee to String format
   public String toString() {
      return String.format("%s, %s\nHired: %s Birthday: %s",
         lastName, firstName, hireDate, birthDate);
   }
} // end class Employee
```

### 图 8.8 | 带有对其他对象引用的 Employee 类。

类 EmployeeTest（图 8.9）分别创建两个 Date 对象来表示 Employee 的生日和雇佣日期。第 8 行创建一个 Employee，并通过向构造函数传递两个 String（表示 Employee 的名和姓）和两个 Date 对象（表示生日和雇佣日期）来初始化其实例变量。第 10 行隐式调用 Employee 的 toString 方法以显示其实例变量的值，并证明对象已正确初始化。

```java
// Fig. 8.9: EmployeeTest.java
// Composition demonstration.
public class EmployeeTest {
   public static void main(String[] args) {
      Date birth = new Date(7, 24, 1949);
      Date hire = new Date(3, 12, 1988);
      Employee employee = new Employee("Bob", "Blue", birth, hire);
      System.out.println(employee);
   }
}
```

### 图 8.9 | 组合演示。（第 1 部分，共 2 部分）。

```
Date object constructor for date 7/24/1949
Date object constructor for date 3/12/1988
Blue, Bob Hired: 3/12/1988 Birthday: 7/24/1949
```

### 图 8.9 | 组合演示。（第 2 部分，共 2 部分）。

## 8.9 enum 类型

在图 6.8 中，我们介绍了基本的 enum 类型，它定义了一组表示为唯一标识符的常量。在该程序中，enum 常量表示游戏的状态。在本节中，我们讨论 enum 类型与类之间的关系。与类一样，所有 enum 类型都是引用类型。enum 类型通过 enum 声明来声明，它是一个逗号分隔的 enum 常量列表——该声明可以选择包含传统类的其他组件，例如构造函数、字段和方法（你马上就会看到）。每个 enum 声明都声明一个 enum 类，并有以下限制：

- enum 常量是隐式 final 的。
- enum 常量是隐式 static 的。
- 任何使用 new 运算符尝试创建 enum 类型对象的行为都会导致编译错误。

enum 常量可以在任何可以使用常量的地方使用，例如在 switch 语句的 case 标签中以及用于控制增强 for 语句。

### 在 enum 类型中声明实例变量、构造函数和方法

图 8.10 演示了 enum 类型中的实例变量、构造函数和方法。enum 声明包含两部分——enum 常量和 enum 类型的其他成员。

```java
// Fig. 8.10: Book.java
// Declaring an enum type with a constructor and explicit instance fields
// and accessors for these fields

public enum Book
{
   // declare constants of enum type
   JHTP("Java How to Program", "2018"),
   CHTP("C How to Program", "2016"),
   IW3HTP("Internet & World Wide Web How to Program", "2012"),
   CPPHTP("C++ How to Program", "2017"),
   VBHTP("Visual Basic How to Program", "2014"),
   CSHARPHTP("Visual C# How to Program", "2017");

   // instance fields
   private final String title; // book title
   private final String copyrightYear; // copyright year

   // enum constructor
   Book(String title, String copyrightYear) {
      this.title = title;
      this.copyrightYear = copyrightYear;
   }

   // accessor for field title
   public String getTitle() {
      return title;
   }

   // accessor for field copyrightYear
   public String getCopyrightYear() {
      return copyrightYear;
   }
}
```

### 图 8.10 | 声明带有构造函数和显式实例字段及这些字段访问器的 enum 类型：（第 1 部分，共 2 部分）。

### 图 8.10 | 声明带有构造函数和显式实例字段及这些字段访问器的 enum 类型。（第 2 部分，共 2 部分。）

第一部分（第 7–12 行）声明六个常量。每个常量后面可以选择跟随传递给 enum 构造函数的参数（第 19–22 行）。与类中的构造函数一样，enum 构造函数可以指定任意数量的参数并且可以重载。在此示例中，enum 构造函数需要两个 String 参数——一个指定书名，另一个指定版权年份。为了正确初始化每个 enum 常量，我们在其后跟随包含两个 String 参数的括号。

第二部分（第 13–32 行）声明 enum 类型的其他成员——实例变量 title 和 copyrightYear（第 15–16 行）、一个构造函数（第 19–22 行）以及两个方法（第 25–27 行和第 30–32 行），分别返回书名和版权年份。enum 类型 Book 中的每个 enum 常量都是 enum 类型 Book 的一个对象，拥有其自身的实例变量副本。

### 使用 enum 类型 Book

图 8.11 测试 Book enum 并说明如何遍历其常量范围。对于每个 enum，编译器都会生成静态方法 values（在第 10 行调用），它返回一个按声明顺序排列的 enum 常量数组。第 10–13 行显示常量。第 12 行调用 enum Book 的 getTitle 和 getCopyrightYear 方法以获取与常量关联的书名和版权年份。当将 enum 常量转换为 String 时（例如，第 11 行中的 book），常量的标识符将用作其 String 表示形式（例如，第一个 enum 常量的 JHTP）。

```java
// Fig. 8.11: EnumTest.java
// Testing enum type Book.
import java.util.EnumSet;

public class EnumTest {
   public static void main(String[] args) {
      System.out.printf("All books:%n");

      // print all books in enum Book
      for (Book book : Book.values()) {
         System.out.printf("%-10s%-45s%n", book,
            book.getTitle(), book.getCopyrightYear());
      }

      System.out.printf("%n%sDisplay a range of enum constants:%n%n");

      // print first four books
      for (Book book : EnumSet.range(Book.JHTP, Book.CPPHTP)) {
         System.out.printf("%-10s%-45s%n", book,
            book.getTitle(), book.getCopyrightYear());
      }
   }
}
```

### 图 8.11 | 测试 enum 类型 Book。（第 1 部分，共 2 部分）。

| | | |
|---|---|---|
| 所有图书： | | |
| JHTP | Java 程序设计 | 2018 |
| CHTP | C 程序设计 | 2016 |
| IW3HTP | Internet & 万维网 程序设计 | 2012 |
| CPPHTP | C++ 程序设计 | 2017 |
| VBHTP | Visual Basic 程序设计 | 2014 |
| CSHARPHTP | Visual C# 程序设计 | 2017 |
| 显示 enum 常量范围： | | |
| JHTP | Java 程序设计 | 2018 |
| CHTP | C 程序设计 | 2016 |
| IW3HTP | Internet & 万维网 程序设计 | 2012 |
| CPPHTP | C++ 程序设计 | 2017 |

### 图 8.11 | 测试 enum 类型 Book。（第 2 部分，共 2 部分）。

第 18–21 行使用类 EnumSet（包 java.util）的静态方法 range 来显示 enum Book 的常量范围。方法 range 接受两个参数——范围中的第一个和最后一个 enum 常量——并返回一个包含这两个常量之间（包含这两个常量）的所有常量的 EnumSet。例如，表达式 EnumSet.range(Book.JHTP, Book.CPPHTP) 返回一个包含 Book.JHTP、Book.CHTP、Book.IW3HTP 和 Book.CPPHTP 的 EnumSet。增强 for 语句可以与 EnumSet 一起使用，就像与数组一起使用一样，因此第 18–21 行使用它来显示 EnumSet 中每本书的书名和版权年份。类 EnumSet 提供了几个其他静态方法，用于从同一 enum 类型创建 enum 常量集合。

> **常见编程错误 8.4**
> 在 enum 声明中，在 enum 类型的构造函数、字段和方法之后声明 enum 常量是语法错误。

