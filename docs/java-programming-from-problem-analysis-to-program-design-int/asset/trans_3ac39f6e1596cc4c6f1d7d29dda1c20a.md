

你已经知道接口是一种特殊的类。接口与实际的类有何不同？

一个 **接口** 是一种只包含抽象方法和/或命名常量的类。接口使用保留字 **interface** 代替保留字 **class** 来定义。例如，接口 `WindowListener` 的定义是：

```
public interface WindowListener
{
    public void windowOpened(WindowEvent e);
    public void windowClosing(WindowEvent e);
    public void windowClosed(WindowEvent e);
    public void windowIconified(WindowEvent e);
    public void windowDeiconified(WindowEvent e);
    public void windowActivated(WindowEvent e);
    public void windowDeactivated(WindowEvent e);
}
```

接口 `ActionListener` 的定义是：

```
public interface ActionListener
{
    public void actionPerformed(ActionEvent e);
}
```

## 示例 10-8

下面的类实现了接口 `ActionListener` 和 `WindowListener`：

```
public class ExampleInterfaceImp implements ActionListener,
    WindowListener
{
    //...
}
```

> 注意 请回顾，如果一个类包含抽象方法，则必须声明为抽象类。此外，你不能实例化抽象类的对象。因此，如果一个类实现了一个接口，它必须为接口的每个方法提供定义；否则，你不能实例化该类类型的对象。

## 通过接口实现多态

如上所述，接口的主要用途之一是允许 GUI 程序处理多种类型的事件，例如窗口事件、鼠标事件和动作事件。这些事件由单独的接口处理。接口也可用于抽象数据类型的实现。像 C++ 等其他一些语言一样，你不能将类的定义与其方法的定义分开。如果类的用户查看类的定义，用户也可以查看方法的定义。也就是说，类的实现细节不能（直接）与其规范细节分开。在现实中，类的用户只应关心规范，而不应关心实现。实现这一点的一种方法是定义一个包含方法标题和/或命名常量的接口。然后你可以定义实现该接口的类。用户可以查看接口，了解类实现了哪些操作。

正如你可以为继承层次结构中的类创建多态引用一样，你也可以使用接口创建多态引用。你可以使用接口名称作为引用变量的类型，该引用变量可以指向任何实现该接口的类的任何对象。但是，因为接口只包含方法标题和/或命名常量，你不能创建接口的对象。

假设你有以下接口：

```
public interface Employee
{
    public double wages();
    public String department();
}
```

现在你使用接口 Employee 声明一个引用变量。例如，以下语句将 newEmployee 声明为 Employee 类型的引用变量：

```
Employee newEmployee;
```

但是，以下语句是非法的，因为你不能实例化接口的对象：

```
newEmployee = new Employee(); //illegal
```

假设你有两种类型的员工——兼职和全职。你可以定义实现接口 Employee 的类 FullTimeEmployee。你可以使用引用变量 newEmployee 创建 FullTimeEmployee 类的对象。例如，以下语句创建该类的一个对象：

```
newEmployee = new FullTimeEmployee();
```

以下语句调用方法 wages：

```
double salary = newEmployee.wages();
```

以类似的方式，如果类 PartTimeEmployee 实现了接口 Employee，则以下语句创建该类的一个对象：

```
newEmployee = new PartTimeEmployee();
```

除了实现接口 Employee 的方法外，类 FullTimeEmployee 还可以包含其他方法。假设类 FullTimeEmployee 包含方法

```
public void updatePayRate(double increment)
{
 //...
}
```

则以下语句将生成编译器错误：

```
newEmployee.updatePayRate(25); //causes compiler error
```

此错误的原因是，因为 `newEmployee` 是类型 `Employee` 的引用变量，它可以指向类 `FullTimeEmployee` 的对象或类 `PartTimeEmployee` 的对象，但它只能保证其指向的对象可以使用方法 `wages` 和 `department`。但是，如果我们知道 `newEmployee` 指向类 `FullTimeEmployee` 的对象，那么使用适当的强制类型转换运算符，我们可以按如下方式调用方法 `updatePayRate`：

```
((FullTimeEmployee)newEmployee).updatePayRate(25);
```

你可以根据需要扩展或扩充层次结构，以容纳更多种类的员工。例如，董事会成员可能是另一种员工，从而扩展层次结构。或者，可能有两种全职员工：领取固定薪水的和按小时计酬的。Java 提供了灵活性来容纳扩展和扩充，并表示这些类关系。

你也可以使用 `interface` 名称来声明方法的参数。在这种情况下，任何实现该接口的类的任何引用变量都可以作为（实际）参数传递给该方法。

## 组合（聚合）

组合是关联两个类的另一种方式。在 **组合（聚合）** 中，一个类的一个或多个成员是一个或多个其他类的对象。组合可以被视为一种“has-a”关系；例如，“每个人都有出生日期”。

如第 8 章示例 8-8 中定义的类 `Person`，存储一个人的名和姓。假设我们想跟踪其他信息，例如个人 ID 和出生日期。因为每个人都有个人 ID 和出生日期，我们可以定义一个新类 `PersonalInfo`，其中一个成员是类型 `Person` 的对象。我们可以为类 `PersonalInfo` 声明其他成员来存储个人 ID 和出生日期。

首先，我们定义另一个 `class`，`Date`，仅用于存储一个人的出生日期，然后从类 `Person` 和 `Date` 构造 `class PersonalInfo`。这样，我们可以演示如何使用两个类定义一个新类。

要定义 `class Date`，我们需要三个实例变量来存储月份、日期和年份。需要对日期执行的一些操作是设置日期和打印日期。以下语句定义了 `class Date`：

```
public class Date
{
    private int dMonth;        //variable to store the month
    private int dDay;          //variable to store the day
    private int dYear;         //variable to store the year

    //Default constructor
    //The instance variables dMonth, dDay, and dYear are set to
    //the default values.
    //Postcondition: dMonth = 1; dDay = 1; dYear = 1900;
    public Date()
    {
        dMonth = 1;
        dDay = 1;
        dYear = 1900;
    }

    //Constructor to set the date
    //The instance variables dMonth, dDay, and dYear are set
    //according to the parameters.
    //Postcondition: dMonth = month; dDay = day;
    //             dYear = year;
    //
    public Date(int month, int day, int year)
    {
        dMonth = month;
        dDay = day;
        dYear = year;
    }

    //Method to set the date
    //The instance variables dMonth, dDay, and dYear are set
    //according to the parameters.
    //Postcondition: dMonth = month; dDay = day;
    //             dYear = year;
    //
    public void setDate(int month, int day, int year)
    {
        dMonth = month;
        dDay = day;
        dYear = year;
    }

    //Method to return the month
    //Postcondition: The value of dMonth is returned.
    public int getMonth()
    {
        return dMonth;
    }

    //Method to return the day
    //Postcondition: The value of dDay is returned.
```

