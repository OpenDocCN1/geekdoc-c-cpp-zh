

## 8.10 垃圾回收

每个对象都使用系统资源，例如内存。当不再需要资源时，我们需要一种有纪律的方式将资源归还给系统；否则，可能会发生“资源泄漏”，这将阻止资源被你的程序或可能其他程序重复使用。JVM 执行自动垃圾回收以回收不再使用的对象所占用的内存。当对象不再有任何引用时，该对象就有资格被回收。回收通常发生在 JVM 执行其垃圾回收器时，这可能要过一段时间才会发生，甚至在程序终止之前根本不会发生。因此，C 和 C++ 等其他语言中常见的内存泄漏（因为在这些语言中内存不会自动回收）在 Java 中不太可能发生，但仍然可能以微妙的方式发生。除了内存泄漏之外，其他资源泄漏也可能发生。例如，应用程序可能会打开磁盘上的文件以修改其内容——如果应用程序不关闭文件，它必须终止，之后任何其他应用程序才能使用该文件。

### 关于类 Object 的 finalize 方法的说明

Java 中的每个类都有类 Object（包 java.lang）的方法，其中之一是方法 finalize。（你将在第 9 章了解更多关于类 Object 的信息。）你永远不应该使用方法 finalize，因为它可能会引起许多问题，并且不确定它是否会在程序终止之前被调用。

finalize 的原始意图是允许垃圾回收器在回收对象内存之前，对对象执行终止清理工作。现在，对于任何使用系统资源（例如磁盘上的文件）的类，更好的做法是提供一个程序员可以调用的方法，以便在程序中不再需要资源时释放资源。当你将 AutoCloseable 对象与 try-with-resources 语句一起使用时，它们可以降低资源泄漏的可能性。顾名思义，AutoCloseable 对象在 try-with-resources 语句完成对对象的使用后会自动关闭。我们将在第 11.12 节中更详细地讨论这一点。

![](img/4280821619cd5e3c795c4b5e26f298e0_403_0.png)

## 8.11 静态类成员

每个对象都有类的所有实例变量的副本。在某些情况下，特定变量的只有一个副本应由类的所有对象共享。在这种情况下使用静态字段——称为类变量。静态变量表示类范围的信息——类的所有对象共享同一份数据。静态变量的声明以关键字 static 开头。

### 动机：静态

让我们通过一个示例来说明静态数据。假设我们有一个包含火星人和其他太空生物的视频游戏。每个火星人倾向于勇敢，并且愿意攻击其他太空生物，前提是火星人意识到至少有四个其他火星人在场。如果存在少于五个火星人，它们每个都会变得胆小。因此，每个火星人需要知道 martianCount。我们可以将 martianCount 作为实例变量赋予类 Martian。如果我们这样做，那么每个火星人都会有该实例变量的单独副本，并且每次创建新火星人时，我们都必须更新每个火星人对象中的实例变量 martianCount。这会因冗余副本而浪费空间，因更新单独副本而浪费时间，并且容易出错。相反，我们将 martianCount 声明为 static，使 martianCount 成为类范围的数据。每个火星人都可以看到 martianCount，仿佛它是类 Martian 的实例变量，但只维护一个静态 martianCount 的副本。这节省了空间。我们通过让火星人构造函数递增静态 martianCount 来节省时间——只有一个副本，因此我们不必为每个火星人对象递增单独的副本。

**软件工程观察 8.9**
当类的所有对象都必须使用变量的同一副本时，使用静态变量。

### 类作用域

静态变量具有类作用域——它们可以在类的所有方法中使用。我们可以通过对类的任何对象的引用来访问类的公共静态成员，或者通过用类名和一个点（.）限定成员名来访问，例如 Math.sqrt(2)。类的私有静态类成员只能通过类的方法由客户端代码访问。实际上，即使不存在类的对象，静态类成员也存在——它们在类加载到内存中时即可用于执行。要在不存在类的对象时（即使存在时也一样）访问公共静态成员，请在静态成员前加上类名和一个点（.），例如 Math.PI。要在不存在类的对象时访问私有静态成员，请提供一个公共静态方法，并通过用类名和一个点限定其名称来调用它。

**软件工程观察 8.10**
即使未实例化该类的任何对象，静态类变量和方法也存在，并且可以使用。

### 静态方法不能直接访问实例变量和实例方法

静态方法不能直接访问类的实例变量和实例方法，因为即使未实例化类的任何对象，也可以调用静态方法。出于同样的原因，不能在静态方法中使用 this 引用。this 引用必须指向类的特定对象，并且在调用静态方法时，其类的对象可能根本不在内存中。

**常见编程错误 8.5**
如果静态方法仅使用方法名调用同一类中的实例方法，则会发生编译错误。同样，如果静态方法尝试仅使用变量名访问同一类中的实例变量，也会发生编译错误。

**常见编程错误 8.6**
在静态方法中引用 this 是编译错误。

### 跟踪已创建的 Employee 对象数量

我们的下一个程序声明了两个类——Employee（图 8.12）和 EmployeeTest（图 8.13）。类 Employee 声明私有静态变量 count（图 8.12，第 6 行）和公共静态方法 getCount（第 32–34 行）。静态变量 count 维护迄今已创建的类 Employee 对象的数量。该类变量在第 6 行初始化为 0。如果未初始化静态变量，编译器会为其分配默认值——在此例中为 0，即 int 类型的默认值。

```
// Fig. 8.12: Employee.java
// static variable used to maintain a count of the number of
// Employee objects in memory.

public class Employee {
   private static int count = 0; // number of Employees created
   private String firstName;
   private String lastName;

   // initialize Employee, add 1 to static count and
   // output String indicating that constructor was called
   public Employee(String firstName, String lastName) {
      this.firstName = firstName;
      this.lastName = lastName;

      ++count; // increment static count of employees
      System.out.printf("Employee constructor: %s %s; count = %d%n",
         firstName, lastName, count);
   }

   // get first name
   public String getFirstName() {
      return firstName;
   }

   // get last name
   public String getLastName() {
      return lastName;
   }

   // static method to get static count value
   public static int getCount() {
      return count;
   }
}
```

图 8.12 | 用于维护内存中 Employee 对象数量的静态变量。

当 Employee 对象存在时，变量 count 可以在 Employee 对象的任何方法中使用——本示例在构造函数（第 16 行）中递增 count。公共静态方法 getCount（第 32–34 行）返回迄今已创建的 Employee 对象的数量。当不存在类 Employee 的对象时，客户端代码可以通过类名调用方法 getCount 来访问变量 count，例如 Employee.getCount()。

