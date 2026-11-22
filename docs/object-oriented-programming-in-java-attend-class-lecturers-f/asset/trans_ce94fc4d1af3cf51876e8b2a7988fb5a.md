

### 输出

![](img/6ec362c19fdbeea7adcd81233ec12ee4_74_0.png)

分析：我们可以看到，我们正在使用 <classname>.<member Name> 访问静态成员，即我们不需要创建对象来访问这些变量。

## 实现-2：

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

### 输出

![](img/6ec362c19fdbeea7adcd81233ec12ee4_75_0.png)

### 分析：

仔细查看输出。注意输出的顺序。你可以看到静态块中的语句打印在输出的最上方。即使在静态块执行之前，静态变量也已初始化。随后静态块更改了这些值（当我们调用静态方法时，这会清晰地反映出来）。

这是因为一旦静态类被加载，所有静态语句就会运行。

你还应该注意另一个重要特征：静态方法只能访问静态成员。

还要注意，我们的静态方法在这里是嵌套的。

## 经验法则：

- 1. 静态方法只能调用其他静态方法。
- 2. 静态方法只能访问静态字段。
- 3. 静态方法不能引用 this 或 super。

学生问：

### 我们可以创建静态类吗？

可以。但有一个限制。静态类应该位于另一个类内部，即它必须是嵌套的。Java 不允许我们创建顶级静态类。

包含静态类的类称为外部类。

请参考下面的示例。这里我们展示了如何创建和使用嵌套静态类和嵌套非静态类（内部类）。

## 实现-3：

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

### 输出

![](img/6ec362c19fdbeea7adcd81233ec12ee4_77_0.png)

学生问：

### 什么是内部类？

如上所述，非静态嵌套类称为内部类。它可以访问外部类的所有变量和方法。

学生问：

### 从静态类，我们可以访问外部类的变量吗？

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

## 类

### 1. 创建一个名为 Vehicle 的类。

该类应包含两个字段：no_of_seats 和 no_of_wheels。为该类创建两个对象：Motorcycle 和 Car。你的输出应显示 Car 和 Motorcycle 的描述。

### UML 类图：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_81_0.png)

### 实现：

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

### 输出

![](img/6ec362c19fdbeea7adcd81233ec12ee4_82_0.png)

## 继承

### 1. 编写一个简单程序来实现层次继承。

### UML 类图：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_82_1.png)

### 实现：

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

### 输出

![](img/6ec362c19fdbeea7adcd81233ec12ee4_84_0.png)

### 2. 编写一个简单程序来实现多重继承。

我们可以像上面的程序一样编写程序（请参阅继承章节中的代码结构）。仅为了多样化，这里我们只使用构造函数。如果你想查看具体方法的实现，请取消下面程序中代码的注释。

### UML 类图：

![](img/6ec362c19fdbeea7adcd81233ec12ee4_84_1.png)

### 实现：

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

