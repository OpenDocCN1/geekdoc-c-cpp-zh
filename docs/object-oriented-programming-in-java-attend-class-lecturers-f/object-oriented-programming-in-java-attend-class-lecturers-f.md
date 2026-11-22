# Java 面向对象编程：在家参加课堂讲座

## 作者来信

亲爱的读者，

欢迎踏上这段旅程。很荣幸向您呈上《Java 面向对象编程：在家参加课堂讲座》。在进入主题之前，我想就该主题及其内容强调几点：

- 1. 本书的目的是帮助您感受 Java 课堂环境。我自 2005 年起便从事教学工作。我在工科和非工科院校都授过课。幸运的是，我的大部分教学工作都基于 Java 及其高级主题。这就是推出这样一本书的真正动机。

- 2. 本书不会讨论如何编写 if-else 语句或简单的 while 循环等内容。您的老师期望您在上课前已完成基础作业。在这里，您的老师将专注于我们可以在 Java 中实现的基本面向对象概念。

- 3. 有了这本书，您会感觉自己正在课堂环境中学习 Java——您的老师将讨论一些问题/主题，向您提问并布置作业。您将被鼓励在进入新主题之前完成这些简单的作业。如果您专注于这门学科并完成这些作业，您肯定会对这门语言建立信心。

- 4. 在一个学期中，完成基础主题需要一定数量的讲座。我们都知道学习是一个持续的过程。因此，本书不适合那些想在 24 小时或 7 天内学习 Java 的人。这完全取决于您。我只能说：本书的设计旨在让您在读完后，对该主题有足够的了解，学习这门强大语言的关键特性，了解我们应该如何在 Java 中编写程序，最重要的是，了解如何进一步深入。

- 5. 最后，这些程序已在 eclipse 中测试。虽然您不需要学习 eclipse。您可以在首选 IDE 中简单运行这些程序。作者选择 eclipse 是因为它广泛用于开发 Java 应用程序。

作者

## 基本术语

### JVM

- 它代表 Java 虚拟机。当我们编译 Java 文件时，会得到一个 .class 文件（而不是 .exe）。该文件包含 Java 字节码，由 JVM 解释。它负责加载、验证和执行代码。我们说 JVM 是平台相关的，因为它负责将字节码转换为特定计算机/机器的机器语言。

### JRE

- 它代表 Java 运行时环境。它包含 JVM、库文件和其他支持文件。要运行 Java 程序，系统必须安装 JRE。因此，我们可以简单地说 JRE = JVM + 一些包。

### JDK

- 它代表 Java 开发工具包。它提供开发 Java 程序和 JRE 所需的工具。这些工具包含 javac.exe、java.exe 等。当我们启动 Java 应用程序时，它将打开 JRE 并加载类，然后执行 main 方法。因此，我们可以得出结论：JDK = JRE + 开发工具。

### 字节码

字节码是 JVM 的机器语言。它们为 JVM 提供指令集。换句话说，它是 Java 代码被编译成的一种虚拟机语言。JVM 之所以出现，是因为它位于这些字节码和我们的物理机器之间。

### 平台

- 我们使用平台一词来指代程序运行的位置。它可以是您的机器、您的完全开发的操作系统等。当我们说一种语言是平台无关的，我们的意思是程序员的代码在不同平台上不会有所不同。

因此，一旦 Java 程序被编译，我们就得到字节码。这些字节码格式在每个平台（Windows/Linux/Solaris 等）上都是相同的。因此，我们需要一个解释器来解释这些字节码并生成特定于机器的代码。现在 JVM 出现了。在 Java 中，这些字节码由适用于所有操作系统的 JVM 解释。因此，要将 Java 程序移植到新平台，我们需要移植 Java 解释器。

因此，JVM 和字节码这一组合使 Java 具有可移植性。

注：因此，底线是 JVM、JRE 和 JDK 这一组合是平台相关的（因为操作系统依赖性），但 Java 是平台无关的。

我们必须记住一个简单的事实：任何机器语言都依赖于机器的操作系统。因此，如果我们依赖于特定于机器的操作系统，我们就不是平台无关的。Java 是平台无关的，因为一旦源代码被编译成标准字节码，这些字节码就是平台无关的。正是由于这一特性，Sun Microsystems 为 Java 创造了 WORA（Write Once Run Anywhere，一次编写，到处运行）的口号。

### IDE

它代表集成开发环境。它们为软件开发提供便利。通常，它们非常智能——为我们提供智能代码补全技术。它们还可以突出显示/建议代码中可能的各种修复。IDE 应该具备源代码编辑器、调试器和构建应用程序的自动化工具。IDE 通常包含编译器或解释器（或两者兼有）。我们在这里使用了 eclipse，它同时包含这两者。

### 安装

我们需要两样主要东西。

- 1. JDK
- 2. IDE

访问页面：

http://www.oracle.com/technetwork/java/javase/downloads/index.html

或

要下载 JDK，请直接前往：

http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

您将看到类似这样的屏幕：

| 产品/文件描述 | 文件大小 | 下载许可协议 |
|---|---|---|
| Linux ARMv6/v7 硬浮点 ABI | 77.69 MB | jdk-8u65-linux-arm32-vfp-hflt.gz |
| Linux ARM v6/v7 硬浮点 ABI | 74.06 MB | jdk-8u65-linux-arm64-vfp-hflt.gz |
| Linux x86 | 174.48 MB | jdk-8u65-linux-i586.rpm |
| Linux x86 | 174.48 MB | jdk-8u65-linux-i586.tar.gz |
| Linux x64 | 152.28 MB | jdk-8u65-linux-x64.rpm |
| Linux x64 | 192.66 MB | jdk-8u65-linux-x64.tar.gz |
| Mac OS X x64 | 227.14 MB | jdk-8u65-macosx-x64.dmg |
| Solaris SPARC 64-bit (SVR4 package) | 139.71 MB | jdk-8u65-solaris-sparcv9.tar.Z |
| Solaris SPARC 64-bit | 140.98 MB | jdk-8u65-solaris-sparcv9.tar.gz |
| Solaris x64 (SVR4 package) | 140.22 MB | jdk-8u65-solaris-x64.tar.Z |
| Solaris x64 | 139.42 MB | jdk-8u65-solaris-x64.tar.gz |
| Windows x86 | 187.40 MB | jdk-8u65-windows-i586.exe |
| Windows x64 | 191.24 MB | jdk-8u65-windows-x64.exe |
| Windows x64 | 198.57 MB | jdk-8u65-windows-x64.exe |

请根据您的系统配置（例如 32 位/64 位、Windows/Linux 等）尝试下载最新版本。

要下载 eclipse IDE：

前往此处。

https://eclipse.org/downloads/

如上所述，请根据您的系统配置尝试下载最新版本。





## 命名规范

Class: 应以大写字母开头，且应为名词，例如 MyClass、String 等。

Interface/s: 应以大写字母开头，且应为形容词，例如 Runnable、Remote。

Method/s: 应以小写字母开头，且为动词，例如 main()、showMyMethod() 等。

Variable/s: 应以小写字母开头，例如 myIntegerValue、myDoubleValue、myName 等。

Package/s: 应全部为小写字母，例如 mypackage、package1 等。

Constants: 应全部为大写字母，例如 MY_CONSTANT 等。

除少数特殊情况外，我们已在全书中努力保持这些规范。

## 简介

### 历史：

1991年6月，James Gosling、Mike Sheridan 和 Patrick Naughton 发起了 Java 语言项目。Gosling 办公室外有一棵橡树。据说，这就是该语言最初被命名为 Oak 的原因。后来他们将项目重命名为 Green（他们的团队也被称为 Green 团队）。最后，他们将其重命名为 Java。Green 项目由 Sun Microsystems 发起。

团队成员希望这个名称在性质上非常独特，同时能反映即将到来的技术本质。因此，他们选取了“Dynamic”、“Revolutionary”、“Silk”、“Jolt”、“DNA”等名称。

*James Gosling 后来表示，Java 是与 Silk 一起的首选之一。但最终他们选择了 Java，因为大多数团队成员都喜欢这个名字。*

Java 于 2006 年 11 月 13 日开源。Sun 公司于 2007 年 5 月 8 日通过将 Java 的所有核心代码在自由软件/开源分发条款下提供，完成了该过程（除了他们不拥有版权的一小部分代码）。

后来 Oracle Corporation 收购了 Sun Microsystems，收购过程于 2010 年 1 月 27 日完成。

### 主要目标：

这些特性是 Java 的主要关注点：

- 简单、面向对象且易于熟悉。
- 健壮性和安全性
- 体系结构中立且可移植。
- 高性能能力。
- 解释型、多线程和动态。

### 我们的第一个程序：

现在让我们来看看我们的第一个程序。我们将在这里打印 *Hello World*。

```
package javaclassnotes.programs;

public class HelloWorld
{
    public static void main(String args[])
```

```
{
    System.out.println("Hello World.");
}
}
```

#### 输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_15_0.png)

#### 分析：

- 首先，在整本书中，我们已将程序组织到包中。但对于此程序，这不是强制性的。在学习完关于包的章节后，这将变得清晰。

- 这是 main 方法的基本结构。每个关键字的含义和重要性将逐渐对你清晰。因此，暂时你必须遵循此结构。

- 我们的源文件名是 HelloWorld.java。我们需要为 Java 文件使用 .java 扩展名。这是编译器的要求。

- Java 区分大小写。

- main：程序将从此处开始。
- public：访问说明符。访问说明符用于控制成员的可见性。
- static：它允许我们在不实例化特定类实例的情况下调用 main()。我们稍后将分析“static”。
- void：返回类型。
- String args[]：args 是 String 类实例的数组。String 对象用于存储字符串。
- println：用于显示信息。
- System.out：此时难以解释。我们只需知道 System 是一个类，out 是与控制台关联的输出流。

测验：

输出将是什么？

```
class Hello {
static void main(String args[])
{
    System.out.println("Hello World.")
}
}
```

输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_16_0.png)

因此，我们在这里不能省略 public 关键字。

测验：

输出将是什么？

```
class Hello
{
public static int main(String args[])
{
    System.out.println("Hello World.")
    return 0;
}
}
```

输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_16_1.png)

因此，请记住 main 方法的返回类型应为 void。

测验：

输出将是什么？

```
class HelloWorld
{
static public void main(String args[])
{
    System.out.println("Hello World.")
}
}
```

输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_17_0.png)

因此，我们可以看到可以更改顺序。而不是 public static void main(...)，我们可以写：static public void main(...)。但我们将始终使用约定。

## 类

类：

类是一个蓝图或模板。它将描述其对象的行为。

对象：

对象是类的一个实例。

面向对象编程（OOP）基于这两个概念。使用类，我们正在创建一个新数据类型，对象用于保存数据（字段）和方法。对象行为可以通过这些方法公开。

假设，我们说 Sachin 是一名板球运动员。如果我们对板球有一些了解，我们可以预测 Sachin 要么作为击球手，要么作为投球手，要么作为守门员（或全能选手）。这里 Cricketer 是一个类，Sachin 可以被视为该类的一个对象。

现在回到我们的 Cricketer 类。假设 Sourav 是一名板球运动员。以同样的方式，我们可以预测 Sourav 是击球手、投球手或守门员。现在我们可以看到 Sachin 和 Sourav 都是 Cricketer 类的对象，但它们有各自的身份。显然，Sourav 和 Sachin 在比赛中展示技能的方式不同，尽管他们参加的是同一场比赛。

考虑一个不同的领域。我们可以将我们的宠物狗或猫视为 Animal 类的一个对象。

现在进入编程。假设我们的类名是 A。那么我们可以使用以下语句创建类 A 的一个对象“obA”：

```
A ob=new A();
```

实际上，上述行可以分解为以下两行：

```
A obA;
```

```
obA=new A();
```

最初 obA 是一个引用。直到这一点，没有分配内存。但一旦 new 出现，内存就被分配。

必须注意的是，在第二行中，类名后跟一对括号。这些用于构造函数。构造函数用于描述创建对象时会发生什么。构造函数可以有不同的属性。但如果我们的类没有特别定义构造函数，Java 将提供一个默认构造函数。在上面的示例中，我们使用了默认构造函数。

一个简单的类演示：

在这里，我们的类名是 ClassA。它只有一个字段 i，类型为 int。这里 i 的值已经关联了值 5。因此，我们可以预测，如果我们为这个类创建一个对象，该类的对象将有一个名为 i 的整数，其中 i 的值将是 5。

为了方便您参考，我们在这里为我们的类 ClassA 创建了 2 个对象 obA 和 obB。我们测试了对象中 i 的值。您可以看到两者的值都是 5。

```
class ClassA
{
    int i=5;
}
```

```
class ClassEx1
{
    public static void main(String args[])
    {
        System.out.println("*** A Simple class with 2 objects-obA And obB ***");
        ClassA obA=new ClassA();
        ClassA obB=new ClassA();
        System.out.println("obA.i ="+ obA.i);
        System.out.println("obB.i ="+ obB.i);
    }
}
```

输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_19_0.png)

### 类演示-2：

在这里，我们提供了自己的构造函数。我们可以看到，现在我们可以用不同的值初始化对象。obA 将整数 i 初始化为 20，obB 将整数 i 初始化为 30。

```
class ClassA
{

```

```
int i;
ClassA(int i)
{
    this.i=i;
}
```

```
class ClassEx3
{
    public static void main(String args[])
    {
        System.out.println("**** A Simple class with 2 objects-obA And obB ****");
        System.out.println("**** obA.i And obB.i are different here ****");
        ClassA obA=new ClassA(20);
        ClassA obB=new ClassA(30);
        System.out.println("obA.i ="+ obA.i);
        System.out.println("obB.i ="+ obB.i);
    }
}
```

输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_20_0.png)

学生问：

老师，这里 this 有什么用？

好问题。“this” 用于引用当前对象。如果我们这样编写代码，可以省略 this 的使用：

```
class ClassA
{
    int i;//instance variable
```





```
ClassA(int myInt)//myInt-local variable
{
   i=myInt;
}
}
```

我们熟悉这样的代码：a=5；这里我们将5赋值给a。但是我们能写5=a；吗？不行。编译器会报错。

这里myInt是我们的局部变量（在方法、块或构造函数内部可见），i是我们的实例变量（在类内部但方法、块或构造函数外部声明）

因此，如果不用myInt而使用i，我们需要向编译器说明我们的意图。它不应该对“哪个值被赋给哪里”感到困惑。这里我们将局部变量的值赋给实例变量，编译器应当清楚地理解我们的意图。使用this.i=i；编译器将清楚地理解局部变量i的值被赋给实例变量i。

### 类演示-3:

这里我们使用了两个构造函数。浏览程序。请注意，我们可以在此处用默认值初始化对象。如果在对象创建过程中使用默认构造函数，实例变量i将被初始化为7。我们也可以通过非默认构造函数提供不同的值。

```
class ClassA
{
   int i;
   ClassA()
   {
       this.i=7;
   }
   ClassA(int i)
   {
       this.i=i;
   }
}
```

```
class ClassEx3
{
public static void main(String args[])
{
	System.out.println("**** A Simple class with 2 objects-obA And obB ****");
	System.out.println("**** Different type of constructors are used here ****");
	ClassA obA=new ClassA();
	ClassA obB=new ClassA(25);
	System.out.println("obA.i ="+obA.i);
	System.out.println("obB.i ="+obB.i);
}
}
```

#### 输出:

![](img/6ec362c19fdbeea7adcd81233ec12ee4_22_0.png)

#### 作业:

- 1. 创建一个名为Vehicle的类。该类应包含两个字段 - no_of_seats和no_of_wheels。为此类创建两个对象 - Motorcycle和Car。你的输出应显示Car和Motorcycle的描述。

## 继承

继承的主要目标是促进可重用性并消除冗余（代码方面）。这里子类获得其父类的特性。所谓父类，是指在类层次结构中相对于另一个类（称为子类）位于更高层级的类。

### 类型:

通常，我们处理4种继承类型。

### 单继承:

一个子类派生自一个基类。

![](img/6ec362c19fdbeea7adcd81233ec12ee4_24_0.png)

图：单继承

代码格式如下：

```
class Parent
{
//your code...
}
class Child extends Parent
{
//your code...
}
```

### 层次继承:

多个子类可以派生自一个基类。

![](img/6ec362c19fdbeea7adcd81233ec12ee4_24_1.png)

图：层次继承

代码格式如下：

```
class Parent
{
    //your code...
}
class Child1 extends Parent
{
    //your code...
}
class Child2 extends Parent
{
    //your code...
}
```

### 多级继承:

在此中，父类拥有孙类。

![](img/6ec362c19fdbeea7adcd81233ec12ee4_25_0.png)

图：多级继承

### 教师提问:

现在尝试用Java代码实现这个概念。

### 解决方案:

代码格式如下：

```
class Parent
{
//your code...
}
class Child extends Parent
{
//your code...
}
class GrandChild extends Child
{
//your code...
}
```

### 多重继承:

在此中，一个子类可以从多个父类派生。

![](img/6ec362c19fdbeea7adcd81233ec12ee4_26_0.png)

图：多重继承

请注意，Java不支持这种类型的继承（通过类）。也就是说，在Java中，子类不能从多个父类派生。为了处理这种情况，我们需要了解接口。

### 注意:

还有另一种继承类型称为混合继承。这是上述一种或多种继承类型的组合。

### 继承的简单程序:

```
class ParentClass
{
public void show()
{
System.out.println("I am in Parent Class");
}
}
```

```
class ChildClass extends ParentClass
{
}
```

```
class Example1
{
public static void main(String args[])
{
ChildClass child1=new ChildClass();
//Calling show() through ChildClass object
child1.show();
}
}
```

#### 输出:

![](img/6ec362c19fdbeea7adcd81233ec12ee4_27_0.png)

#### 学生提问:

### *Java为什么不支持通过类进行多重继承？*

主要原因是避免歧义。它们在某些典型场景中可能会造成混淆，例如：

假设在我们的父类中有一个名为show()的方法。父类有多个子类——比如说child1和child2，它们为了各自的目的以不同的方式重写该方法。代码可能如下所示：

```
class Parent
{
public void show()
{
System.out.println ("I am in Parent");
}
}
```

```
class Child1 extends Parent
{
public void show()
{
System.out.println ("I am in Child-1");
}
}
```

```
class Child2 extends Parent
{
public void show()
{
System.out.println ("I am in Child-2");
}
}
```

现在假设我们的孙类同时从Child1和Child2派生，但它没有重写show()方法。

![](img/6ec362c19fdbeea7adcd81233ec12ee4_28_0.png)

因此，现在我们有一个歧义——GrandChild将从哪个类继承/调用show()——Child1还是Child2？为了消除这种歧义，Java不支持通过类进行多重继承。这个问题有一个著名的名称——菱形问题。

### 教师提问:

### 我们可以在Java中拥有混合继承吗？

这是一个有趣的问题。请仔细思考。混合继承可以是上述两种或多种继承类型的组合。因此，只要我们不试图组合任何通过类的多重继承，这个问题的答案就是肯定的。如果我们的意图是创建这种混合继承，其中需要任何形式的多重继承（通过类），Java将不支持该概念。

### 注意:

请记住，在Java中，Object（在java.lang包中）是所有类的超类。因为所有其他类直接或间接都是该类的继承者。

### 作业:

- 1. 编写一个简单程序以实现层次继承。
- 2. 编写一个简单程序以实现多级继承。

## 特殊关键字：super

在Java中，我们有一个特殊关键字 - super。它用于以高效的方式访问父类（超类）的成员。每当子类想要引用其直接父类时，都应该使用此关键字。

我们可以通过这个简单示例来考察super的用法。

```
package javaclassnotes.testprograms;


class A2
{
 int a;
 int b;
 A2(int a,int b)
 {
 System.out.println("I am in Parent constructor");
 this.a=a;
 this.b=b;
 }

 void parentMethod()
 {
 System.out.println("I am a Parent method");
 }
}

 class B2 extends A2
 {
int c;
B2(int a, int b,int c)
{
    super(a,b);
    System.out.println("I am in Child constructor");
    this.c=c;
}

void childMethod()
{
    System.out.println("I am a Child method");
    System.out.println("Now I am going to call the Parent method");
    super.parentMethod();
}
}
```

```
class Test2
{
    public static void main(String args[])
    {
        System.out.println("*** The use of super keyword Demo***");
        B2 obB2=new B2(1,2,3);
        System.out.println("a in ObB2="+ obB2.a);
        System.out.println("b in ObB2="+ obB2.b);
        System.out.println("c in ObB2="+ obB2.c);
        obB2.childMethod();
    }
}
```

### 输出:

![](img/6ec362c19fdbeea7adcd81233ec12ee4_31_0.png)

我们将通过以下示例考察super的另一种用法。在这里，我们将看到即使父类的实例变量被子类的实例变量隐藏，super也可以允许我们访问超类中的实例变量。

```
package javaclassnotes.testprograms;

class A3
{
int a;
A3()
{
a=25;//some default value
}
}

class B3 extends A3
{
int a;//this will hide a in A3
B3()
{
super.a=12;//for a in parent class
a=50;//for a in B(child class)
}

void display()
{
System.out.println("a in parent class="+ super.a);
System.out.println("a in child class="+ a);
}
}
```





class Test3
{
    public static void main(String args[])
    {
        System.out.println("****The use of super Demo-2****");
        B3 obB3 = new B3();
        obB3.display();
    }
}

输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_32_0.png)

注意：

学生问：

*我们可以使用 super 关键字来调用被子类隐藏的方法吗？*

是的。

## 重载

教师问：

*请考虑下面的程序片段。您注意到任何特定的模式吗？*

```java
int sum(int x, int y)
{
    return x + y;
}
double sum(double x, double y)
{
    return x + y;
}
String sum(String s1, String s2)
{
    return s1.concat(s2);
}
```

学生回答：

是的，老师。我们看到所有方法都有相同的名称“sum”，但从方法体来看，每个方法似乎在做不同的事情。

教师说：是的。你说得对。当我们进行这种编码时，我们称之为方法重载。但你应该注意，虽然方法名称相同，但这里的方法签名不同。

学生问：

**什么是方法签名？**

理想情况下，方法名称与参数的数量和类型共同构成方法签名。Java 编译器可以区分名称相同但参数列表不同的方法。因此，对于 Java 编译器，double sum(double x, double y) 与 int sum(int x, int y) 是不同的。

请考虑下面的程序。这里我们用以下示例来表示方法重载：

```java
package javaclassnotes.programs;
class Addition
{
    int sum(int x, int y)
    {
        return x + y;
    }
    double sum(double x, double y)
    {
        return x + y;
    }
    String sum(String s1, String s2)
    {
        return s1.concat(s2);
    }
}

public class OverloadingEx
{
    public static void main(String args[])
    {
        System.out.println("****Method Overloading Demo****");
        Addition additionOb = new Addition();
        int sumOfIntegers = additionOb.sum(10, 20);
        System.out.println("Sum of 10 and 20 is :" + sumOfIntegers);
        double sumOfDoubles = additionOb.sum(10.5, 20.7);
        System.out.println("Sum of 10.5 and 20.7 is :" + sumOfDoubles);
        String sumOfStrings = additionOb.sum("Amit", "Kumar");
        System.out.println("Concatenation of Amit and Kumar is :" + sumOfStrings);
    }
}
```

### 输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_35_0.png)

教师问：

这是方法重载的示例吗？

```java
int sum(int x, int y)
{
    return x + y;
}
```

```java
int sum(int x, int y, int z)
{
    return x + y + z;
}
```

答案：是的。

教师问：

### 这是方法重载的示例吗？

```java
int sum(int x, int y)
{
    return x + y;
}
```

```java
double sum(int x, int y)
{
    return x + y;
}
```

答案：不。编译器不会将“返回类型”作为区分这些方法的考虑因素。返回类型不被视为方法签名的一部分。

学生问：

### 老师，我们可以有构造函数重载吗？

当然可以。你可以编写类似的程序来实现构造函数重载。

```java
package javaclassnotes.testprograms;
class A1
{
    A1()
    {
        System.out.println("Constructor with no argument");
    }
    A1(int a)
    {
        System.out.println("Constructor with one integer argument");
    }
    A1(int a, double b)
    {
        System.out.println("Constructor with one integer argument and one double argument");
    }
}

class Test1
{
    public static void main(String args[])
    {
        System.out.println("***Constructor Overloading Demo***");
        A1 ob1 = new A1();
        A1 ob2 = new A1(2);
        A1 ob3 = new A1(2, 3.7);
    }
}
```

输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_37_0.png)

学生问：

> **老师，在我看来这也是方法重载。构造函数和方法有什么区别？**

请仔细注意。构造函数与类同名，且没有返回类型。因此，你可以将构造函数视为一种特殊的方法，它与类同名且没有返回类型。但还有许多其他区别：构造函数的主要焦点是初始化对象。它们不能直接调用。

学生问：

> **那么老师，我们可以这样写代码吗？**

```java
class A1
{
    //It is a constructor. It has no return type.
    A1()
    {
        System.out.println("Constructor with no argument");
    }
    //It is a method. It has return types.
    void A1()
    {
        System.out.println("I am a method");
    }
}
```

当然。现在，main 函数内的以下行

```java
A1 ob1 = new A1();
    ob1.A1(5);
```

可以生成如下输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_38_0.png)

## 重写

有时我们想要重新定义或修改父类的行为。在这种情况下，方法重写就派上用场了。请考虑下面的程序。请注意，showMe() 方法在父类和子类中具有相同的签名。

```java
package javaclassnotes.programs;
class ParentClass
{
    public void showMe()
    {
        System.out.println("I am in Parent class");
    }
}
class ChildClass extends ParentClass
{
    public void showMe()
    {
        System.out.println("I am in Child class");
    }
}
class OverridingEx
{
    public static void main(String args[])
    {
        System.out.println("***Method Overriding Demo***");
        ChildClass childOb = new ChildClass();
        childOb.showMe();
    }
}
```

输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_41_0.png)

### 动态方法分派：

这是 Java 中一个非常重要的概念。Java 可以通过这种技术实现运行时多态。这种技术被认为可以实现运行时多态，因为对重写方法的调用是在运行时动态解析的。Java 将根据我们引用的对象调用适当的方法。

```java
package javaclassnotes.programs;
class MyParentClass
{
    public void showMe()
    {
        System.out.println("I am in Parent class");
    }
}
class MyChildClass extends MyParentClass
{
    public void showMe()
    {
        System.out.println("I am in Child class");
    }
}
class DynamicMethodDispatchEx
{
    public static void main(String args[])
    {
        System.out.println("****Dynamic Method Dispatch Demo****");
        MyParentClass parent = new MyParentClass();
        parent.showMe();
        MyChildClass childOb = new MyChildClass();
        /*Parent class reference to a child object*/
        parent = childOb;
        childOb.showMe();
    }
}
```

#### 输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_42_0.png)

#### 要点：

通过父类引用，我们可以引用子类对象，但反之则不适用。

所以，

```java
MyParentClass parent = new MyChildClass(); is ok but
```

```java
MyChildClass child = new MyParentClass(); will raise error.
```

#### 教师问：

> 现在可能存在一些情况，我们想要一个限制：父类中的方法不应被其子类重写。我们如何实现这一点？

在许多面试中，你可能会遇到这个问题。我们必须记住，我们可以通过使用 static、private 或 final 关键字来防止重写。但这里我们只讨论“final”的使用。它非常有帮助，因为编译器本身将防止重写过程。

```java
class ParentClass
{
    //Use of final to prevent overriding
    final public void showMe()
    {
        System.out.println("I am in Parent class");
    }
}
```

```java
class ChildClass extends ParentClass
{
    //Cannot override now: It is not allowed
    public void showMe()
    {
        System.out.println("I am in Child class");
    }
}
```

因此，使用上述代码，编译器将引发错误。

## 抽象类

这些是不完整的类，我们无法从此类类型实例化对象。

一般来说，如果一个类包含至少一个不完整/抽象方法，那么该类本身就是抽象类。通过“抽象方法”这一术语，我们的意思是该方法具有声明（或签名）但没有实现。

当超类可以定义一个通用形式（将由其子类共享）并将填充详细信息的责任传递给其子类时，这种技术很有用。

一个简单的抽象类演示：

实现-1：

```java
package javaclassnotes.programs;
abstract class MyAbstractClass
{
    public abstract void showMe();
}
class MyConcreteClass extends MyAbstractClass
{
    @Override
    public void showMe()
    {
        System.out.println("I am from concrete class:");
        System.out.println("I am supplying the method body for showMe()");
    }
}
class AbstractClassEx
{
    public static void main(String args[])
    {
        System.out.println("***Abstract class Demo***");
        //Illegal:Cannot instantiate
    }
}


```
//MyAbstractClass abstractOb=new MyAbstractClass();
MyConcreteClass concreteOb=new MyConcreteClass();
concreteOb.showMe();
}
}
```

![](img/6ec362c19fdbeea7adcd81233ec12ee4_45_0.png)

抽象类也可以包含具体方法。子类可以重写这些方法，也可以不重写。

### 实现-2:

```java
package javaclassnotes.programs;
abstract class AbstractClass
{
public abstract void showMe();
public void completeMethod1()
{
System.out.println(" Originally,I am from completeMethod1 in MyAbstractClass.But,I am complete.");
}
public void completeMethod2()
{
System.out.println(" Originally,I am from completeMethod2 in MyAbstractClass.But,I am also complete.");
}
}
class ConcreteClass extends AbstractClass
{
@Override
public void showMe()
{
System.out.println("I am from concrete class:");
System.out.println("I am supplying the method body for showMe()");
}
//It wants to override completeMethod1() in MyAbstractClass
public void completeMethod1()
{
System.out.println("I am overriding completeMethod1 of MyAbstractClass.");
}
}
```

```java
class AbstractClassEx2
{
public static void main(String Args[])
{
System.out.println("***Abstract class Demo2***");
ConcreteClass concreteOb=new ConcreteClass();
concreteOb.showMe();
//It will show that completeMethod1 is redefined in MyConcreteClass.
concreteOb.completeMethod1();
//It will show the details of completeMethod2 defined in MyAbstractClass.
concreteOb.completeMethod2();
//Following declaration will be fine
AbstractClass abstractRef=new ConcreteClass();
abstractRef.completeMethod1();
}
}
```

![](img/6ec362c19fdbeea7adcd81233ec12ee4_46_0.png)

#### 输出:

这里可以实现动态方法分派的概念吗？可以。以下声明完全没问题，它将调用 ConcreteClass 的 CompleteMethod1。

```java
AbstractClass abstractRef=new ConcreteClass();
abstractRef.completeMethod1();
```

#### 学生问:

##### 抽象类可以包含字段吗?

可以。

以下示例将演示如何在这里使用动态方法分派的概念。此外，该程序将展示抽象类可以包含字段。

### 实现-3:

```java
package javaclassnotes.programs;

abstract class AbstractClass3
{

public int myInt=5;

public abstract void showMe();

public void completeMethod1()
{

System.out.println("I am originally from completeMethod1 in MyAbstractClass.But,I am complete.");

}

}

class ConcreteClass3 extends AbstractClass3
{

@Override
public void showMe()
{

System.out.println("I am from concrete class:");
System.out.println("I am supplying the method body for showMe()");

}

}

class AbstractClassEx3
{
    public static void main(String Args[])
    {
        System.out.println("****Abstract class Demo3****");
        AbstractClass3 abstractRef=new ConcreteClass3();
        abstractRef.completeMethod1();
        System.out.println("myInt in AbstractClass3="+abstractRef.myInt);
    }
}
```

![](img/6ec362c19fdbeea7adcd81233ec12ee4_48_0.png)

#### 输出:

#### 学生问:

> 假设在一个类中有 50 多个方法，其中只有一个是抽象方法。我们仍然需要将类标记为抽象类吗?

可以。如果一个类包含至少一个抽象方法，那么该类本身就是抽象类。你可以从一般角度思考——abstract 关键字用于表示不完整性。因此，如果你的类包含一个不完整的方法，那么你的类本身就是不完整的，因此需要用 abstract 关键字标记。

因此，简单的公式是：只要你的类至少有一个抽象方法，你的类本身就是一个抽象类。

### 教师问:

现在考虑一种反向场景。假设，你将类标记为抽象类，但其中没有抽象方法，如下所示：

```java
abstract class AbstractClass
{
public void completeMethod1()
{
    System.out.println("A complete method");
}

public void completeMethod2()
{
    System.out.println("Another complete method.");
}
}
```

### 我们可以编译该程序吗?

可以。它仍然会被编译，但到目前为止，你无法为此类创建对象。

### 学生问:

那么老师，你如何从抽象类创建对象?

我们已经提到过，我们无法从抽象类创建对象。

### 学生问:

老师，在我看来，如果抽象类没有被继承，它几乎没有用处。我的理解正确吗?

是的。

### 学生问:

如果一个类扩展抽象类，它必须实现所有抽象方法吗?

它可以实现父类中的所有抽象方法，也可以不实现。简单的公式是，如果你想创建类的对象，该类需要是完整的，即不应包含任何抽象方法。因此，如果子类无法提供所有抽象方法的实现（即方法体），它应该再次用 abstract 关键字标记，如下示例所示。

```java
abstract class AbstractClass
{
    public abstract void inCompleteMethod1();
    public abstract void inCompleteMethod2();
}
```

```java
abstract class child1 extends AbstractClass
{
    @Override
    public void inCompleteMethod1()
    {
        System.out.println("Implementing the inCompleteMethod1()");
    }
}
```

### 学生问:

具体类是一个不是抽象类的类——我的理解正确吗?

是的。

### 学生问:

我们可以将方法同时标记为 abstract 和 final 吗?

不可以。想想看，声明 abstract 是为了允许重写，而声明 final 是为了防止重写。

### 学生问:

Java 中可以有构造函数重写吗?

不可以。

## 接口

使用接口，我们声明要实现什么，但不指定如何实现。这些与类相似，但没有实例变量，且所有方法都声明为没有方法体（即方法实际上是抽象的）。

我们可以借助接口在运行时支持动态方法解析。一旦定义，一个类可以实现任意数量的接口。

### 实现-1:

```java
package javaclassnotes.programs;
interface MyInterface
{
    void show();
}
class MyClass implements MyInterface
{
    @Override
    public void show()
    {
        System.out.println("MyClass is implementing the Interface method.");
    }
}
public class InterfaceEx1
{
    public static void main(String args[])
    {
        System.out.println("***Interface Example.Demo-1***");
        MyClass myClassOb=new MyClass();
        myClassOb.show();
    }
}
```

#### 输出:

![](img/6ec362c19fdbeea7adcd81233ec12ee4_53_0.png)

### 实现-2:

接口有两个方法。但一个类只实现其中一个。那么该类本身就变成了抽象类。

```java
package javaclassnotes.programs;

interface MyInterface2
{
    void show1();
    void show2();
}

abstract class MyClass2 implements MyInterface2
{
    @Override
    public void show1()
    {
        System.out.println("MyClass2 is implementing the show1() method.");
    }
}
```

注意：所以公式是：一个类需要实现接口中定义的所有方法。否则，它将是一个抽象类。

### 实现-3:

一个类正在实现多个接口。

```java
package javaclassnotes.programs;

interface MyInterface3A
{
    void show3A();
}

interface MyInterface3B
{
    void show3B();
}
class MyClass3 implements MyInterface3A,MyInterface3B
{
    @Override
    public void show3A()
    {
        System.out.println("MyClass3 is implementing the show3A() method of Interface3A");
    }
    @Override
    public void show3B() {
        System.out.println("MyClass3 is implementing the show3B() method of Interface3B");
    }

}

public class InterfaceEx3 {
    public static void main(String args[])
    {
        System.out.println("***Interface Example.Demo-3***");
        MyClass3 myClassOb=new MyClass3();
        myClassOb.show3A();
        myClassOb.show3B();
    }
}
```

#### 输出:



![](img/6ec362c19fdbeea7adcd81233ec12ee4_55_0.png)

### 学生提问：

在上面的程序中，接口中的方法名称不同。但是，如果两个接口都包含相同的方法名称，我们可以实现它们吗？

请查看以下实现。

### 实现-4:

```
package javaclassnotes.programs;

//Both of the interface have the same method name “show()”。
interface MyInterface4A
{
    void show();
}
interface MyInterface4B
{
    void show();
}
class MyClass4 implements MyInterface4A,MyInterface4B
{
    @Override
    public void show()
    {
        System.out.println("MyClass4 is implementing the show() method ");
    }
}
public class InterfaceEx4 {
    public static void main(String args[])
{
System.out.println("**** Interface Example.Demo-4****");

//All the 3 callings are legal.
MyClass4 myClassOb=new MyClass4();
myClassOb.show();

MyInterface4A inter4A=myClassOb;
inter4A.show();

MyInterface4B inter4B=myClassOb;
inter4B.show();
}
}
```

输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_56_0.png)

### 学生提问：

### 接口可以扩展/实现另一个接口吗？

它可以扩展，但不能实现（按定义）。

### 实现-5:

```
package javaclassnotes.programs;

interface Interface1
{
void showInterface1Method();
}

interface Interface2
{
void showInterface2Method();
}

//Interface extending another interfaces
interface Interface3 extends Interface1,Interface2
{
void showInterface3Method();
}

class MyClass5 implements Interface3
{
//Now MyClass5 needs to implement methods from Interface1,Interface2 and Interface3

@Override
public void showInterface1Method() {
System.out.println("MyClass5 is implementing the showInterface1() method");
}

@Override
public void showInterface2Method() {
System.out.println("MyClass5 is implementing the showInterface2() method");
}

@Override
public void showInterface3Method() {
System.out.println("MyClass5 is implementing the showInterface3() method");
}
}
}
public class InterfaceEx5 {
    public static void main(String args[])
    {
        System.out.println("*****Interface Example.Demo-5*****");
        System.out.println("*****Interface can extend interfaces*****");
        MyClass5 myClassOb=new MyClass5();
        myClassOb.showInterface1Method();
        myClassOb.showInterface2Method();
        myClassOb.showInterface3Method();
    }
}
```

#### 输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_58_0.png)

### 标记/标签接口：

一个为空的接口被称为标记/标签接口。

```
//tagging interface
```

```
interface ITaggingInterface
{

}
```

### 教师提问：

**你能告诉我：我们为什么需要标记接口吗？**

- 1. 我们可以创建一个共同的父类。
- 2. 一个类可以声明其在集合中的成员身份，例如，如果我们的类实现了 Serializable 接口，它就变成可序列化的。因此，我们的类实际上通过多态性变成了接口类型。即使一个类实现了标记接口，也不需要定义任何新方法，因为接口本身没有此类方法。

教师提问：

### *你能告诉我：抽象类和接口有什么区别吗？*

- 1. 抽象类可以包含具体方法，但接口不能。
- [我们稍后会讨论这一点。现在在 Java 8 中，我们有一个名为“default”的关键字。我们可以在接口中使用此关键字来提供一些默认实现，请参见下面的实现-6]。
- 2. 抽象类只能有一个父类（可以扩展另一个抽象类或具体类），接口可以有多个父接口。接口只能扩展其他接口。
- 3. 接口的成员默认为 public。抽象类可以有其他修饰符，例如 private、protected 等。
- 4. 接口中的变量默认为 static final。抽象类可以有非 final 变量。

学生提问：

### *先生，那么我们如何决定是使用抽象类还是接口？*

好问题。我认为，如果我们想要一些集中式或默认行为，抽象类是更好的选择。因为在这里我们可以提供一些默认实现（在抽象类的情况下）。另一方面，接口实现是从零开始的。它们表示某种规则——要做什么（例如，你必须实现该方法），但它们不会强制你如何去做。此外，当我们试图实现多重继承的概念时，更倾向于使用接口。

但与此同时，我们也要记住，如果我们需要在接口中添加一个新方法，那么我们需要跟踪该接口的所有实现，并在所有这些位置为该方法提供具体实现。抽象类在这方面更有优势——我们可以在抽象类中添加一个带有默认实现的新方法，我们的现有代码可以平稳运行。

因此，现在 Java 针对这一点进行了特别处理，Java 8 引入了 default 关键字的使用。在 Java 8 中，我们可以在方法签名之前加上 default 关键字，并提供默认实现。接口方法默认为 public，因此我们不需要用 public 关键字标记它。

### 实现-6:

请考虑以下实现：

```
package javaclassnotes.programs;
interface MyDefaultInterface
{
void show();
default void defaultMethod()
{
System.out.println("It is a default implementation in the interface");
}
}
class MyClass6 implements MyDefaultInterface
{
@Override
public void show()
{
System.out.println("MyClass is implementing the Interface method.");
}
}

public class UseOfDefaultEx
{
public static void main(String args[])
{
System.out.println("****Interface Example.Demo-6****");
System.out.println("****Use of default****");
MyDefaultInterface interfaceOb=new MyClass6();
interfaceOb.show();
interfaceOb.defaultMethod();
}
}
```

#### 输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_61_0.png)

### 作业：

你有两个类 A 和 B。类 A 包含一个抽象方法 showA()。你还有一个名为 Inter 的接口。在 Inter 中，你有一个方法 showInter()。现在编写一个简单的程序，其中 B 将实现 A 和 Inter 中定义的方法。

## 包

考虑一个简单的场景。你可以在一个 Java 文件中两次使用相同的类名吗？不可以。编译器会提出问题并指向此命名冲突。因此，每次定义类时，我们都需要选择唯一的命名约定。但我们必须记住，在实际编程中，类名应该足够有意义，因此项目中两个不同的程序员可能会为他们的类选择相同的名称。那么我们如何处理这种情况呢？包将在这些场景中拯救我们。

我们可以将类/接口等捆绑在我们自己的包中。包帮助我们避免命名冲突和/或控制可见性。我们可以以这样的方式控制包内的可见性，即我们的特定类可能会或不会暴露给外部世界（无论是包内还是包外）。

包体现为目录。在 Eclipse 中创建包非常简单。我们甚至不需要考虑 Java 运行时将如何找到其中的适当包或类。否则，我们需要特别关注 CLASSPATH 环境变量。

我们必须记住以下几点：

- 1. 包语句应位于源文件的顶部。如果我们没有显式定义此语句，那么所有类/接口等都将位于当前默认包中。
- 2. 当一个类引用同一包中的另一个类时，不需要包含包语句。否则，我们需要使用完全限定类名，如 `<packagename>.<classname>`，或者使用 import 语句。
- 3. 整个包可以像这样导入：`import <packagename>.*;` 或者，如果我们只想从包中导入特定类，请使用：`import <packagename>.<classname>`
- 4. 包名必须遵循目录结构。

### 在 Eclipse IDE 中创建包：

- 1. 单击 File 菜单 -> New -> Package





![](img/6ec362c19fdbeea7adcd81233ec12ee4_64_0.png)

- 2. 提供所需信息并单击完成。

![](img/6ec362c19fdbeea7adcd81233ec12ee4_64_1.png)

- 3. 现在你将在包资源管理器视图中看到该包，例如，它可能如下所示：

```
JavaClassNotes
javaclassnotes
assignments
programs
testprograms
```

> [注意：在此包中，已有一些我们之前创建的包和类。]

- 4. 现在右键单击包名->新建->类/包等，以将类/子包等放入创建的包中。它可能具有以下结构：

#### 实现：

现在让我们通过一个示例来了解。考虑两家旅行公司-a 和 b。公司 a 为果阿和喀拉拉组织旅游。公司 b 为果阿和安达曼组织旅游。任何游客都可以向它们咨询任何特定旅游套餐的信息。

这里我们涵盖了以下两种场景：

- 1. 较不具挑战性的情况：

只有公司 a 为喀拉拉组织旅游，只有公司 b 为安达曼组织旅游。

- 2. 更具挑战性的情况：

请注意，两家公司都在为果阿提供旅游。我们需要通过 GoaPackage 类获取信息。[请注意两个包都使用相同的类名]

### Eclipse 包资源管理器视图：

```
tour.company
a
GoaPackage.java
KeralaPackage.java
b
AndamanPackage.java
GoaPackage.java
```

```java
// GoaPackage.java [For Company A, in tour.company.a package]
package tour.company.a;
public class GoaPackage
{
int basic_price=10000;
public void ShowPrice()
{
System.out.println("***Tariff for Goa tour in Company A***" );
System.out.println("For two person , Goa tour package is Rs. "+ basic_price*2);
System.out.println("For four person , Goa tour package is Rs. "+ basic_price*4 );
    System.out.println("******************");
}
}
```

```java
// KeralaPackage.java [For Company A, in tour.company.a package]
package tour.company.a;

public class KeralaPackage
{
int basic_price=7000;
public void ShowPrice()
{
    System.out.println("***Tariff for Kerala tour in Company A***");
    System.out.println("For two person , Kerala tour package is Rs. "+ basic_price*2 );
    System.out.println("For four person , Kerala tour package is Rs. "+ basic_price*4 );
    System.out.println("******************");
}
}
```

```java
// AndamanPackage.java [For Company B, in tour.company.b package]
package tour.company.b;

public class AndamanPackage
{
int basic_price=12000;
public void ShowTariff()
{
    System.out.println("***Tariff for Andaman tour in Company B***");
    System.out.println("For two person , Andaman tour package is Rs. "+ basic_price*2 );
    System.out.println("For four person , Andaman tour package is Rs. "+ basic_price*4 );
    System.out.println("**********");
}
}
```

```java
// GoaPackage.java [For Company B, in tour.company.b package]
package tour.company.b;
public class GoaPackage
{
int basic_price=15000;
int serviceTax=2000;
public void ShowTariff()
{
int forTwoPerson=basic_price*2 +serviceTax;
int forFourPerson=basic_price*4 +serviceTax;
System.out.println("***Tariff for Goa tour in Company B***");
System.out.println("In Company A:For two person , Goa tour package is Rs. "+ forTwoPerson);
System.out.println("In Company A:For four person , Goa tour package is Rs. "+ forFourPerson );
System.out.println("**************************");
}
}
```

```java
//Our main
package javaclassnotes.programs;
/*
import tour.company.a.KeralaPackage;
import tour.company.a.GoaPackage;
//or, simply use the following statement*/
import tour.company.a.*;
 //For company B packages
import tour.company.b.*;

public class PackageEx {
public static void main(String args[])
{
System.out.println("****Package Example Demo****");
// Only CompanyA has KeralaPackage
KeralaPackage keralaPackageInA=new KeralaPackage();
keralaPackageInA.ShowPrice();
//Only CompanyB has AndamanPackage
AndamanPackage companyBAndamanPackage=new AndamanPackage();
companyBAndamanPackage.ShowTariff();
//Company A and B both have package for //Goa.
tour.company.a.GoaPackage companyAGoaPackage=new tour.company.a.GoaPackage();
//GoaPackage companyAGoaPackage=new //GoaPackage();
companyAGoaPackage.ShowPrice();
tour.company.b.GoaPackage companyBGoaPackage=new tour.company.b.GoaPackage();
companyBGoaPackage.ShowTariff();
}
}
```

#### 输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_68_0.png)

### 注意：

- 1. 请记住，在 Java 中，java.lang 包中的所有类默认都会被导入。
- 2. 你必须记住以下表格中的可见性控制机制：

| | public | protected | private | 默认/无修饰符 |
|---|---|---|---|---|
| 同一类 | 是 | 是 | 是 | 是 |
| 同一包中的子类 | 是 | 是 | 否 | 是 |
| 同一包中的非子类 | 是 | 是 | 否 | 是 |
| 不同包中的子类 | 是 | 是 | 否 | 否 |
| 不同包中的非子类 | 是 | 否 | 否 | 否 |

## 重温 OOP 概念

面向对象编程的基本特征如下：

- 1. 类和对象
- 2. 多态性
- 3. 抽象
- 4. 封装
- 5. 继承
- 6. 消息传递
- 7. 动态绑定。

教师问：

**你能告诉我们在 Java 中是如何涵盖这些内容的吗？**

- 1. 类和对象 - 几乎每个示例中我们都使用了类和对象。
- 2. 多态性 - 方法重载和重写。
- 3. 抽象 - 抽象类和接口。
- 4. 封装 - 每个类都可以作为示例。更有效的示例可以是带有私有成员和 getter-setter 的类。
- 5. 继承 - 继承中的示例。
- 6. 消息传递 - 主要在多线程环境中观察到。但动态方法分派示例也可归为此类。
- 7. 动态绑定 - 通过动态方法分派（方法重写）中的示例。

学生问：

**多态性有哪些不同类型？**

- 1. 编译时多态性 - 需要调用哪个方法由编译器解析。因此，它也称为早期绑定。由于调用早早解析，通常速度更快。
- 2. 运行时多态性（或动态多态性） - 需要调用哪个方法将在运行时决定。这就是为什么它也称为晚期绑定，并且与早期绑定相比速度较慢。

学生问：

### Java 是否支持类似 C/C++ 的指针？

不支持。主要原因之一是我们可以访问超出预期数据边界的内容，这非常危险。除此之外，如果支持指针，内存管理将变得繁琐，因为在许多情况下，它们容易出错。我们认为，只要我们在 Java 执行环境中，就永远不会感到需要使用指针。

### static 关键字的使用

有时我们需要可以在不创建该类任何对象的情况下使用的变量。为了实现这一目的，我们使用关键字 static 标记成员。当成员前面带有关键字 static 时，该成员可以在创建该类的任何对象之前访问，即在这种情况下我们不需要引用任何对象。

请参考以下示例：

实现-1：

```java
package javaclassnotes.programs;

class StaticDemo1
{
//static members
static int myStaticInt=5;
static String myStaticString="I am a static string";
//Non static members
int myNonStaticInt=25;
}

public class StaticEx1
{
public static void main(String args[])
{
    System.out.println("***Use of static variables***");
//We can call static members with the class name itself
//No need to create objects
System.out.println("myStaticInt value is : "+StaticDemo1.myStaticInt);
System.out.println("myStaticString value is : "+StaticDemo1.myStaticString);
//Error:We cannot call instance variable with class name.
//System.out.println("myNonStaticInt value is : "+StaticDemo1.myNonStaticInt);
}
}
```





#### 输出

![](img/6ec362c19fdbeea7adcd81233ec12ee4_74_0.png)

分析：我们可以看到，我们正在使用 <classname>.<member Name> 访问静态成员，即我们不需要创建对象来访问这些变量。

#### 实现-2：

让我们看看另一个示例。这里我们将使用静态方法和静态块来测试静态变量的初始化。

```java
package javaclassnotes.programs;

class StaticEx2
{
//static members
static int myStaticInt=1;
static String myStaticString="No string";
//instance variable
int nonStaticInt=25;
//static method
static void setValuesToStaticMembers()
{
    System.out.println("I am inside the static method now.");
    System.out.println("myStaticInt="+ myStaticInt);
    System.out.println("myStaticString="+ myStaticString);
//error:Can access only static fields from here
//System.out.println("myNonStaticInt="+ myNonStaticInt);
}
//static block
static
{
    System.out.println("I am a static block");
    System.out.println("Before my change :");
    System.out.println("myStaticInt="+ myStaticInt);
    System.out.println("myStaticString="+ myStaticString);
    System.out.println("I am changing the values now...");
    myStaticInt=5;
    myStaticString="I am a static string";
}
public static void main(String args[])
{
System.out.println("***Use of static methods and static blocks***");
StaticEx2.setValuesToStaticMembers();
}
}
```

##### 输出

![](img/6ec362c19fdbeea7adcd81233ec12ee4_75_0.png)

##### 分析：

仔细查看输出。注意输出的顺序。你可以看到静态块中的语句打印在输出的最上方。即使在静态块执行之前，静态变量也已初始化。随后静态块更改了这些值（当我们调用静态方法时，这会清晰地反映出来）。

这是因为一旦静态类被加载，所有静态语句就会运行。

你还应该注意另一个重要特征：静态方法只能访问静态成员。

还要注意，我们的静态方法在这里是嵌套的。

### 经验法则：

- 1. 静态方法只能调用其他静态方法。
- 2. 静态方法只能访问静态字段。
- 3. 静态方法不能引用 this 或 super。

学生问：

#### 我们可以创建静态类吗？

可以。但有一个限制。静态类应该位于另一个类内部，即它必须是嵌套的。Java 不允许我们创建顶级静态类。

包含静态类的类称为外部类。

请参考下面的示例。这里我们展示了如何创建和使用嵌套静态类和嵌套非静态类（内部类）。

#### 实现-3：

```java
package javaclassnotes.programs;

//Java doesn't allow us to create top-level static classes,it must be nested.
class OuterClass
{
//static class
static class MyStaticClass
{
    public static void showStaticMethod()
    {
        System.out.println("I am a static method");
    }
}
//non static inner class
public class MyNonStaticClass
{
    public void showNonStaticMethod()
    {
        System.out.println("I am a NonStatic method");
    }
}
}
```

```java
class StaticClassEx
{
public static void main(String args[])
{
System.out.println("****Static and Inner Class Demo****");
//Call Static method
OuterClass.MyStaticClass.showStaticMethod();
//CallNonStatic method
OuterClass.MyNonStaticClass obNonStatic=(new OuterClass()).new MyNonStaticClass();
obNonStatic.showNonStaticMethod();
}
}
```

##### 输出

![](img/6ec362c19fdbeea7adcd81233ec12ee4_77_0.png)

学生问：

### 什么是内部类？

如上所述，非静态嵌套类称为内部类。它可以访问外部类的所有变量和方法。

学生问：

#### 从静态类，我们可以访问外部类的变量吗？

答案是：仅当这些变量是静态时才可以。请参考下面的示例。以下代码片段是正确的：

```java
class OuterClass
{
static int outer_int=25;
//static class
static class MyStaticClass
{
    public static void showStaticMethod()
    {
        System.out.println("I am a static method");
        System.out.println("Outer_int = "+outer_int);
    }
}
}
```

但如果 outer_int 是非静态的，编译器会报错。

## 作业：

- 1. 假设你已经组建了一支板球队。现在你的队伍将与对手队伍比赛。你必须知道，哪支队伍先击球（或投球）将通过抛硬币决定，你需要派出你的队长参加。因此，首先，你必须选举一名队长。同时，你必须知道你只能选一名队长。所以，如果你没有这样的队长，你将选出一名并派他去抛硬币。否则，你只需派已经提名的队长去抛硬币。你能设计这个吗？

## 作业解答

### 类

#### 1. 创建一个名为 Vehicle 的类。

该类应包含两个字段：no_of_seats 和 no_of_wheels。为该类创建两个对象：Motorcycle 和 Car。你的输出应显示 Car 和 Motorcycle 的描述。

#### UML 类图：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_81_0.png)

#### 实现：

[无需包含包语句。但一旦你理解包的概念，我们会发现它对于构建程序的有组织结构非常有用。]

```java
package javaclassnotes.assignments;

class MyVehicle
{

int no_of_wheels;
int no_of_seats;
MyVehicle(int wheels,int seats)
{
    no_of_wheels=wheels;
    no_of_seats=seats;
}

public void showVehicle()
{
    System.out.print("Description.");
    System.out.println("\n*******************");
    System.out.println("It has "+ no_of_wheels+ " wheels");
    System.out.println("It has "+ no_of_seats+ " seats\n");
}
}
```

```java
class ClassAssignment_1_Demo
{
    public static void main(String args[])
    {
        System.out.print("***Assignment on Class***\n n ");
        MyVehicle car=new MyVehicle(4,4);
        MyVehicle motorCycle=new MyVehicle(2,0);
        System.out.print("Car ");
        car.showVehicle();
        System.out.print("Motorcycle ");
        motorCycle.showVehicle();
    }
}
```

#### 输出

![](img/6ec362c19fdbeea7adcd81233ec12ee4_82_0.png)

### 继承

#### 1. 编写一个简单程序来实现层次继承。

#### UML 类图：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_82_1.png)

#### 实现：

```java
package javaclassnotes.assignments;

class Vehicle
{
    public void showVehicle()
    {
        System.out.println("I am in Vehicle");
    }
}
class Car extends Vehicle
{
    public void showVehicle()
    {
        System.out.println("I am in Car");
    }
}
class Motorcycle extends Vehicle
{
    public void showVehicle()
    {
        System.out.println("I am in Motorcycle");
    }
}
class HierarchicalInheritanceEx
{
    public static void main(String args[])
    {
        System.out.println("***Hierarchical Inheritance Demo***");
        Car c=new Car();
        c.showVehicle();
        Motorcycle m=new Motorcycle();
        m.showVehicle();
    }
}
```

#### 输出

![](img/6ec362c19fdbeea7adcd81233ec12ee4_84_0.png)

#### 2. 编写一个简单程序来实现多重继承。

我们可以像上面的程序一样编写程序（请参阅继承章节中的代码结构）。仅为了多样化，这里我们只使用构造函数。如果你想查看具体方法的实现，请取消下面程序中代码的注释。

#### UML 类图：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_84_1.png)

#### 实现：

```java
package javaclassnotes.assignments;

class Parent
{
public Parent()
{
System.out.println("I am in Parent constructor");
}
/*public void showMe()
{
System.out.println("I am a Parent");
*/
}
class Child extends Parent
{
public Child()
{
System.out.println("I am in Child constructor");
}
/*public void showMe()
{
System.out.println("I am a Child");
*/
}
class GrandChild extends Child
{
public GrandChild()
{
System.out.println("I am in GrandChild constructor");
}
/*public void showMe()
{
System.out.println("I am a GrandChild");
*/
}
class MultilevelInheritanceEx
{
public static void main(String args[])
{
System.out.println("****Multilevel Inheritance Demo****");
//Parent p=new Parent();
//p.showMe();
Child c=new Child();
//c.showMe();
GrandChild g=new GrandChild();
//g.showMe();
}
}
```



![](img/6ec362c19fdbeea7adcd81233ec12ee4_86_0.png)

注意输出。每当我们要初始化子类对象时，父类构造函数会自动首先被调用。这就是为什么，子类构造函数会先调用父类构造函数。同样，我们的 GrandChild 类构造函数会先调用其父类（即 Child 类构造函数），而它又会先调用其父类（即 Parent 类构造函数）的构造函数。

### 使用 static 关键字

1. 假设你已经组建了一支板球队。现在你的队伍将要对阵一支对手队伍。你必须知道，哪支队伍先击球（或投球）将通过抛硬币决定，你需要派出队长参加。因此，首先，你必须选举一名队长。同时，你必须知道，你只能选一名且只能选一名队长。所以，如果你还没有这样的队长，你将选出一名并派他去抛硬币。否则，你只需派出已经提名的队长去抛硬币。你能设计这个吗？

#### UML 类图：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_86_1.png)

#### 实现：

```
package javaclassnotes.assignments;

class NominateACaptain
{
private static NominateACaptain _captain;
//We make the constructor private to prevent the use of “new”
private NominateACaptain() { }
// public static synchronized MakeACaptain getCaptain()
public static NominateACaptain getCaptain()
{
// Lazy initialization
if (_captain == null)
{ _captain = new NominateACaptain();
System.out.println("We have selected the captain for our team");
}
else
{
System.out.print(" We already have a Captain.");
System.out.println(" We'll send for the toss.");
}
return _captain;
}
}

class StaticAssignmentDemo
{
public static void main(String[] args)
{
System.out.println("***Static Assignment Demo**\n");
System.out.println("Trying to make a captain for our team");
NominateACaptain c1 = NominateACaptain.getCaptain();
System.out.println("Trying to make another captain for our team");
NominateACaptain c2 = NominateACaptain.getCaptain();
if (c1 == c2)
{
System.out.println("c1 and c2 are same instance");
}
}
}
```

#### 输出：

```
***Static Assignment Demo***
Trying to make a captain for our team
We have selected the captain for our team
We have selected the captain for our team
We already have a Captain. We'll send for the toss.
c1 and c2 are same instance
```

## 常见问题解答

现在是时候测试你的理解了。请浏览这些问题。如果有任何疑问，请返回相应的主题。

- 1. 什么是类？
- 2. 什么是对象？
- 3. 对象和引用有什么区别？
- 4. 我们可以在 Java 中实现多重继承吗？
- 5. 我们可以在 Java 中实现混合继承吗？
- 6. 抽象类和接口有什么区别？
- 7. 方法重载和方法重写有什么区别？
- 8. 你如何在 Java 中实现动态多态性？
- 9. "包语句应始终放在最上方"——这是真的吗？
- 10. 什么是 JVM？
- 11. JRE 和 JDK 有什么区别？
- 12. 什么是内部类？
- 13. 你如何在 Java 中创建静态类？
- 14. 你如何在 Java 中实现抽象和封装？
- 15. Java 中静态绑定和动态绑定有什么区别？
- 16. Java 中 "super" 的用途是什么？
- 17. Java 中 "this" 的用途是什么？
- 18. Java 中 "default" 的用途是什么？
- 19. 你可以有一个没有抽象方法的抽象类吗？
- 20. 你可以继承构造函数吗？
- 21. Java 中 "final" 的用途是什么？
- 22. 实例方法和类方法（静态方法）有什么区别？
- 23. 你可以创建静态块吗？它的用途是什么？
- 24. Java 中的默认包是什么？
- 25. Java 支持指针吗？

## 参考文献

- http://www.javatpoint.com/
- http://www.tutorialspoint.com/
- http://beginnersbook.com/
- https://docs.oracle.com/javase/tutorial
- http://freefeast.info/difference-between/difference-between-runtime-polymorphism-and-compile-time-polymorphism/
- http://www.javabeat.net/what-is-the-difference-between-jvm-and-jdk/
- http://www.geeksforgeeks.org/static-class-in-java/
- http://javarevisited.blogspot.in/2015/04/3-ways-to-prevent-method-overriding-in.html
- http://mindprod.com/jgloss/interfacevsabstract.html
- http://www.programmerinterview.com/index.php/java-questions/interface-vs-abstract-class/
- http://www.javaworld.com/article/2077421/learn-java/abstract-classes-vs-interfaces.html

## 致谢

我衷心感谢我的家人、朋友、伟大的老师，以及所有直接或间接支持这个项目的人。虽然这是我的书，但我相信，只有在这些非凡人物的帮助下，我才能完成这项工作。再次感谢所有帮助我完成这个项目、激励他人学习 Java 的人。

## 关于作者

Vaskaran Sarcar（软件工程硕士、MCA、数学学士）是惠普印度软件运营私人有限公司（Hewlett Packard India Software Operation Pvt. Ltd.）的高级软件工程师。他自 2009 年 8 月起一直在 HP 印度 PPS R&D 部门工作。他也是《C# 设计模式》、《JAVA 设计模式》、《Java 设计模式（修订增强版，将于 2015 年 12 月出版）》、《操作系统：计算机科学面试系列》、《Easy manifestation》和《Sweetheart, You Can Also Manifest Your Goal》等书的作者。他早年（2005-2007 年）曾在多所工程学院任教。之后，他获得了 2007-2009 年的印度 MHRD-GATE 奖学金。阅读和学习新事物是他的热情所在。如有任何意见、建议或进一步改进，可通过 vaskaran@rediffmail.com 联系他。

###############################################################################

