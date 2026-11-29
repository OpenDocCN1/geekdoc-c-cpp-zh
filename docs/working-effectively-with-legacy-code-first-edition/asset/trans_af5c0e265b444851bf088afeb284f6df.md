

## 单元测试框架

测试工具有着悠久且多样的历史。几乎每年我都会遇到四五个团队，他们购买了某些昂贵的按座位授权的测试工具，结果这些工具并未物有所值。公平地说，对工具供应商而言，测试是一个棘手的问题，人们常常被一种想法所诱惑：认为可以通过GUI或Web界面进行测试，而无需对应用程序做任何特殊处理。这可以做到，但通常比团队任何人愿意承认的要费力得多。此外，用户界面往往不是编写测试的最佳场所。UI经常变化，且与被测试的功能距离太远。当基于UI的测试失败时，很难找出原因。尽管如此，人们常常花费大量资金，试图使用这类工具完成所有测试。

我遇到过的最有效的测试工具都是免费的。第一个是xUnit测试框架。xUnit最初由Kent Beck用Smalltalk编写，随后由Kent Beck和Erich Gamma移植到Java，它是一个小巧而强大的单元测试框架设计。其主要特点如下：

- 它允许程序员使用正在开发的语言编写测试。
- 所有测试都在隔离环境中运行。
- 测试可以分组为测试套件，以便按需运行和重复运行。

xUnit框架已被移植到大多数主要语言以及不少小众、古怪的语言中。

xUnit设计中最具革命性的地方在于其简洁性和专注度。它让我们能够轻松编写测试，无需繁琐操作。虽然它最初是为单元测试设计的，但你也可以用它编写更大的测试，因为xUnit并不在乎测试的大小。只要测试可以用你正在使用的语言编写，xUnit就能运行它。

在这本书中，大多数示例使用Java和C++。在Java中，JUnit是首选的xUnit测试框架，它与大多数其他xUnit非常相似。在C++中，我经常使用一个名为CppUnitLite的测试框架，是我自己编写的。它看起来相当不同，我也在本章中对其进行了描述。顺便说一句，使用CppUnitLite并非贬低CppUnit的原始作者。很久以前我就是那个人，在我发布CppUnit之后才发现，如果它使用一些C语言惯用法，并且只使用C++语言的一个精简子集，那么它可以小得多、更易于使用，并且可移植性要好得多。

## JUnit

在JUnit中，你通过继承名为TestCase的类来编写测试。

```java
import junit.framework.*;

public class FormulaTest extends TestCase {
    public void testEmpty() {
        assertEquals(0, new Formula("").value());
    }

    public void testDigit() {
        assertEquals(1, new Formula("1").value());
    }
}
```

测试类中的每个方法，如果其签名为void testXXX()（其中XXX是你想要给测试命名的名称），则定义一个测试。每个测试方法可以包含代码和断言。在之前的testEmpty方法中，有代码用于创建一个新的Formula对象并调用其value方法。还有断言代码，用于检查该值是否等于0。如果是，测试通过；否则，测试失败。

简而言之，运行JUnit测试时会发生以下情况。JUnit测试运行器加载一个测试类（如之前所示），然后使用反射来查找所有测试方法。接下来它所做的事有点狡猾。它为每个测试方法创建一个完全独立的对象。从之前的代码来看，它创建了两个对象：一个对象的唯一任务是运行testEmpty方法，另一个对象的唯一任务是运行testDigit方法。如果你想知道这些对象的类是什么，在两种情况下都是一样的：FormulaTest。每个对象都配置为运行FormulaTest上的恰好一个测试方法。关键在于，我们为每个方法都有一个完全独立的对象。它们无法相互影响。下面是一个示例。

```java
public class EmployeeTest extends TestCase {
    private Employee employee;

    protected void setUp() {
        employee = new Employee("Fred", 0, 10);
        TDDate cardDate = new TDDate(10, 10, 2000);
        employee.addTimeCard(new TimeCard(cardDate, 40));
    }

    public void testOvertime() {
        TDDate newCardDate = new TDDate(11, 10, 2000);
        employee.addTimeCard(new TimeCard(newCardDate, 50));
        assertTrue(employee.hasOvertimeFor(newCardDate));
    }

    public void testNormalPay() {
        assertEquals(400, employee.getPay());
    }
}
```

在EmployeeTest类中，我们有一个名为setUp()的特殊方法。setUp方法在TestCase中定义，并在每个测试对象运行测试方法之前执行。setUp方法允许我们创建一组在测试中使用的对象。在每个测试执行之前，这组对象都以相同的方式创建。在运行testNormalPay的对象中，会检查在setUp中创建的员工，看它是否能正确计算一个时间卡（即setUp中添加的那个）的工资。在运行testOvertime的对象中，为该对象在setUp中创建的员工会添加一个额外的时间卡，并检查第二个时间卡是否触发加班条件。setUp方法会为EmployeeTest类的每个对象调用，并且每个对象都会通过setUp获得自己的一组对象。如果你需要在测试执行完成后做一些特殊的事情，可以覆盖TestCase中定义的另一个方法tearDown。它在每个对象的测试方法之后运行。

初次看到xUnit测试框架时，可能会觉得有点奇怪。为什么测试用例类要有setUp和tearDown？为什么我们不能直接在构造函数中创建所需的对象？嗯，我们可以，但请记住测试运行器对测试用例类所做的事。它会遍历每个测试用例类，为每个测试方法创建一组对象。这是一组庞大的对象，但如果这些对象尚未分配所需资源，情况也还不算太糟。通过在setUp中放置代码，仅在需要时创建所需内容，我们可以节省大量资源。此外，通过延迟setUp，我们还可以在能够检测并报告设置过程中可能出现的任何问题的时间点运行它。

## CppUnitLite

当初移植CppUnit时，我尽量让它与JUnit保持一致。我认为对于之前见过xUnit架构的人来说，这样更容易上手，所以这似乎是最好的做法。几乎立刻，我就遇到了一系列在C++中难以或无法干净利落地实现的问题，原因是C++和Java的特性存在差异。主要问题是C++缺乏反射机制。在Java中，你可以保留对派生类方法的引用，在运行时查找方法，等等。而在C++中，你必须编写代码来注册想要在运行时访问的方法。结果，CppUnit变得稍微难以使用和理解。你必须在测试类中编写自己的suite函数，以便测试运行器能够为各个方法运行对象。

```cpp
Test *EmployeeTest::suite()
{
    TestSuite *suite = new TestSuite;
    suite->add(new TestCaller<EmployeeTest>("testNormalPay",
        testNormalPay));
    suite->add(new TestCaller<EmployeeTest>("testOvertime",
        testOvertime));
    return suite;
}
```

不用说，这相当乏味。当你需要在类头文件中声明测试方法、在源文件中定义它们，并在suite方法中注册它们时，很难保持编写测试的积极性。可以使用各种宏方案来解决这些问题，但我选择重新开始。我最终得出了一种方案，有人只需编写这个源文件就能编写测试：

```cpp
#include "testharness.h"
#include "employee.h"
#include <memory>

using namespace std;

TEST(testNormalPay, Employee)
{
    auto_ptr<Employee> employee(new Employee("Fred", 0, 10));
    LONGS_EQUAL(400, employee->getPay());
}
```

这个测试使用了一个名为LONGS_EQUAL的宏，用于比较两个长整数是否相等。它的行为与JUnit中的assertEquals相同，但专门针对long类型。

TEST宏在幕后做了一些肮脏的事情。它创建一个测试类的子类，并将两个参数粘合在一起为其命名（测试名称和被测试类的名称）。然后，它创建该子类的一个实例，该实例配置为运行花括号中的代码。该实例是静态的；当程序加载时，它会将自己添加到一个静态测试对象列表中。之后，测试运行器可以遍历该列表并运行每个测试。

编写完这个小框架后，我决定不发布它，因为宏中的代码实在太过清晰，而我花了大量时间说服人们编写更清晰的代码。我的朋友Mike Hill在我们相遇之前就遇到了类似的问题，并创建了一个名为TestKit的Microsoft特定测试框架，它以同样的方式处理注册。在Mike的鼓舞下，我开始减少小框架中使用的晚期C++特性数量，然后发布了它。（那些问题在CppUnit中曾是个大问题。Nearly

