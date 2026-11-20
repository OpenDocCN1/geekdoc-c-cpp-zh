
lements Payable，因此 Invoice 对象也是一个 Payable 对象，我们可以将 Invoice 对象的引用赋值给 Payable 变量。

### 软件工程观察 10.10
继承和接口在实现 is-a 关系方面相似。实现某个接口的类的对象可以被视为该接口类型的对象。实现某个接口的类的任何子类的对象也可以被视为该接口类型的对象。

### 软件工程观察 10.11
超类与子类之间，以及接口与实现该接口的类之间存在的 is-a 关系在将对象传递给方法时依然成立。当方法参数接收超类或接口类型的实参时，方法会以多态方式处理接收到的实参对象。

### 软件工程观察 10.12
使用超类引用，可以多态地调用超类及其超类中声明的任何方法（例如，类 Object）。使用接口引用，可以多态地调用接口、其超接口（一个接口可以扩展另一个接口）以及类 Object 中声明的任何方法——接口类型的变量必须引用一个对象才能调用方法，而所有对象都具有类 Object 的方法。

## 10.9.5 使用接口 Payable 以多态方式处理发票和员工

PayableInterfaceTest（图 10.14）说明接口 Payable 可用于在单个应用程序中以多态方式处理一组 Invoice 和 Employee 对象。第 7–12 行声明并初始化四个元素的数组 payableObjects。第 8–9 行将 Invoice 对象的引用放入 payableObjects 的前两个元素中。第 10–11 行随后将 SalariedEmployee 对象的引用放入 payableObjects 的最后两个元素中。允许用 Invoice 和 SalariedEmployee 对象初始化元素，因为 Invoice 是一个 Payable，SalariedEmployee 是一个 Employee，而 Employee 是一个 Payable。

```
// Fig. 10.14: PayableInterfaceTest.java
// Payable interface test program processing Invoices and
// Employees polymorphically.
public class PayableInterfaceTest {
public static void main(String[] args) {
// create four-element Payable array
Payable[] payableObjects = new Payable[] {
new Invoice("01234", "seat", 2, 375.00),
new Invoice("56789", "tire", 4, 79.95),
new SalariedEmployee("John", "Smith", "111-11-1111", 800.00),
new SalariedEmployee("Lisa", "Barnes", "888-88-8888", 1200.00)
};
}
System.out.println(
"Invoices and Employees processed polymorphically:");
// generically process each element in array payableObjects
for (Payable currentPayable : payableObjects) {
// output currentPayable and its appropriate payment amount
System.out.printf("%s\n%s: $%,.2f\n",
currentPayable.toString(), // could invoke implicitly
currentPayable.getPaymentAmount());
}
}
```

图 10.14 | 以多态方式处理 Invoice 和 Employee 的 Payable 接口测试程序。（第 1 部分，共 2 部分）。

以多态方式处理的 Invoice 和 Employee：
Invoice：
零件编号：01234（座椅）
数量：2
每件价格：$375.00
应付款项：$750.00

Invoice：
零件编号：56789（轮胎）
数量：4
每件价格：$79.95
应付款项：$319.80

受薪员工：John Smith
社会安全号码：111-11-1111
周薪：$800.00
应付款项：$800.00

受薪员工：Lisa Barnes
社会安全号码：888-88-8888
周薪：$1,200.00
应付款项：$1,200.00

**图 10.14** | 以多态方式处理 Invoice 和 Employee 的 Payable 接口测试程序。（第 2 部分，共 2 部分）。

第 18–23 行 *以多态方式* 处理 `payableObjects` 中的每个 `Payable` 对象，显示每个对象的 `String` 表示形式和付款金额。第 21 行通过 `Payable` 接口引用调用方法 `toString`，尽管 `toString` 未在接口 `Payable` 中声明——所有引用（包括接口类型的引用）都引用扩展 `Object` 的对象，因此都具有 `toString` 方法。（此处也可以隐式调用方法 `toString`。）第 22 行调用 `Payable` 方法 `getPaymentAmount` 以获取 `payableObjects` 中每个对象的付款金额，而不考虑对象的实际类型。输出显示，第 21–22 行中的每个方法调用都会调用适当类的 `toString` 和 `getPaymentAmount` 方法。

## 10.9.6 Java API 中的一些常用接口

开发 Java 应用程序时，您将广泛使用接口。Java API 包含大量接口，许多 Java API 方法接受接口参数并返回接口值。图 10.15 概述了我们在后续章节中使用的 Java API 中一些更流行的接口。

| Interface | Description |
| :--- | :--- |
| Comparable | Java 包含多个比较运算符（例如，<、<=、>、>=、==、!=），允许您比较原始值。但是，这些运算符 _不能_ 用于比较对象。接口 Comparable 用于允许实现该接口的类的对象相互比较。接口 Comparable 通常用于对集合（如 ArrayList）中的对象进行排序。我们在第 16 章“泛型集合”和第 20 章“泛型类和方法：深入探讨”中使用 Comparable。 |
| Serializable | 用于标识其对象可以写入（即序列化）或从中读取（即反序列化）某种存储类型（例如，磁盘上的文件、数据库字段）或跨网络传输的类的接口。 |
| Runnable | 由表示要执行的任务的任何类实现。此类类的对象通常使用称为 _多线程_（在第 23 章“并发”中讨论）的技术并行执行。该接口包含一个方法 run，用于指定对象执行时的行为。 |
| GUI 事件监听器接口 | 您每天都在使用图形用户界面 (GUI)。在 Web 浏览器中，您可能会键入要访问的网站地址，或单击按钮以返回之前的网站。浏览器响应您的交互并执行所需任务。您的交互称为 _事件_，浏览器用于响应事件的代码称为 _事件处理程序_。在第 12 章“JavaFX 图形用户界面：第 1 部分”中，您将开始学习如何构建带有响应用户交互的事件处理程序的 GUI。事件处理程序在实现适当 _事件监听器接口_ 的类中声明。每个事件监听器接口指定一个或多个方法，这些方法必须实现以响应用户交互。 |
| AutoCloseable | 由可与 try-with-resources 语句（第 11 章“异常处理：深入探讨”）一起使用的类实现，以帮助防止资源泄漏。我们在第 15 章“文件、输入/输出流、NIO 和 XML 序列化”和第 24 章“使用 JDBC 访问数据库”中使用此接口。 |

图 10.15 | Java API 中的常用接口。

## 10.10 Java SE 8 接口增强

本节介绍在 Java SE 8 中添加的接口功能。我们将在后续章节中更详细地讨论这些内容。

### 10.10.1 默认接口方法

在 Java SE 8 之前，接口方法只能是 public abstract 方法。这意味着接口指定了实现类必须执行的 _什么_ 操作，但不指定类应 _如何_ 执行这些操作。

从 Java SE 8 开始，接口还可以包含带有具体默认实现的 public 默认方法，这些方法指定了当实现类未重写方法时执行操作的 _如何_ 方式。如果类实现此类接口，则该类也会接收接口的默认实现（如果有）。要声明默认方法，请在方法返回类型之前放置关键字 default，并提供具体的方法实现。

### 向现有接口添加方法

在 Java SE 8 之前，向接口添加方法会破坏任何未实现新方法的实现类。请回顾，如果您未实现接口的每个方法，则必须将类声明为 abstract。

当向原始接口添加默认方法时，实现该原始接口的任何类都不会破坏——该类只需接收新的默认方法。当类实现 Java SE 8 接口时，该类与编译器“签订合同”，表示“我将声明接口指定的所有抽象方法，或我将将我的类声明为 abstract”——实现类不需要重写接口的默认方法，但如果有必要，可以重写。

### 软件工程观察 10.13
Java SE 8 默认方法使您能够通过向现有接口添加新方法来演进这些接口，而不会破坏使用它们的代码。

### 接口与抽象类

在 Java SE 8 之前，通常使用接口（而非抽象类）来处理没有可继承的实现细节（没有字段和方法实现）的情况。使用默认方法，您可以改为在接口中声明常用方法实现。这为您设计类提供了更多灵活性，因为一个类可以实现多个接口，但只能扩展一个超类。

### 10.10.2 静态接口方法

在 Java SE 8 之前，通常将包含用于处理实现接口的对象的静态帮助器方法的类与接口关联起来。在第 16 章中，您将了解包含许多用于处理实现接口 Collection、List、Set 等的对象的静态帮助器方法的类 Collections。例如，Collections 方法 sort 可以对实现接口 List 的任何类的对象进行排序。使用静态接口方法，此类帮助器方法现在可以直接在接口中声明，而不是在单独的类中。

### 10.10.3 函数式接口

从 Java SE 8 开始，任何仅包含一个抽象方法的接口都称为函数式接口——这些接口也称为 SAM（单抽象方法）接口。Java API 中有许多此类接口。您将在本书中使用的一些函数式接口包括：

- *变化监听器*（第 12 章）——您将实现此接口以定义在与滑块图形用户界面控件交互时调用的方法。
- *比较器*（第 16 章）——您将实现此接口以定义可比较两个给定类型对象的方法，以确定第一个对象是小于、等于还是大于第二个对象。
