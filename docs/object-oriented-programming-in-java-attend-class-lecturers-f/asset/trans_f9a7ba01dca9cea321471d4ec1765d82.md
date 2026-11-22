

![](img/6ec362c19fdbeea7adcd81233ec12ee4_55_0.png)

## 学生提问：

在上面的程序中，接口中的方法名称不同。但是，如果两个接口都包含相同的方法名称，我们可以实现它们吗？

请查看以下实现。

## 实现-4:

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

## 学生提问：

## 接口可以扩展/实现另一个接口吗？

它可以扩展，但不能实现（按定义）。

## 实现-5:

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

## 输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_58_0.png)

## 标记/标签接口：

一个为空的接口被称为标记/标签接口。

```
//tagging interface
```

```
interface ITaggingInterface
{

}
```

## 教师提问：

**你能告诉我：我们为什么需要标记接口吗？**

- 1. 我们可以创建一个共同的父类。
- 2. 一个类可以声明其在集合中的成员身份，例如，如果我们的类实现了 Serializable 接口，它就变成可序列化的。因此，我们的类实际上通过多态性变成了接口类型。即使一个类实现了标记接口，也不需要定义任何新方法，因为接口本身没有此类方法。

教师提问：

## *你能告诉我：抽象类和接口有什么区别吗？*

- 1. 抽象类可以包含具体方法，但接口不能。
- [我们稍后会讨论这一点。现在在 Java 8 中，我们有一个名为“default”的关键字。我们可以在接口中使用此关键字来提供一些默认实现，请参见下面的实现-6]。
- 2. 抽象类只能有一个父类（可以扩展另一个抽象类或具体类），接口可以有多个父接口。接口只能扩展其他接口。
- 3. 接口的成员默认为 public。抽象类可以有其他修饰符，例如 private、protected 等。
- 4. 接口中的变量默认为 static final。抽象类可以有非 final 变量。

学生提问：

## *先生，那么我们如何决定是使用抽象类还是接口？*

好问题。我认为，如果我们想要一些集中式或默认行为，抽象类是更好的选择。因为在这里我们可以提供一些默认实现（在抽象类的情况下）。另一方面，接口实现是从零开始的。它们表示某种规则——要做什么（例如，你必须实现该方法），但它们不会强制你如何去做。此外，当我们试图实现多重继承的概念时，更倾向于使用接口。

但与此同时，我们也要记住，如果我们需要在接口中添加一个新方法，那么我们需要跟踪该接口的所有实现，并在所有这些位置为该方法提供具体实现。抽象类在这方面更有优势——我们可以在抽象类中添加一个带有默认实现的新方法，我们的现有代码可以平稳运行。

因此，现在 Java 针对这一点进行了特别处理，Java 8 引入了 default 关键字的使用。在 Java 8 中，我们可以在方法签名之前加上 default 关键字，并提供默认实现。接口方法默认为 public，因此我们不需要用 public 关键字标记它。

## 实现-6:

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

## 输出：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_61_0.png)

## 作业：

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

## 在 Eclipse IDE 中创建包：

- 1. 单击 File 菜单 -> New -> Package

