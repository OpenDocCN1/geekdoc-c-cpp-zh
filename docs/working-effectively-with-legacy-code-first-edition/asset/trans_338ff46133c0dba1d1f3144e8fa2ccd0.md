

TEST(renderBorder, watercolorPane)
{
    ...
    TestingFocusWidget *widget = new TestingFocusWidget;
    WatercolorPane pane(form, border, backdrop);
    pane.supersedeCursor(widget);
    LONGS_EQUAL(0, pane.getComponentCount());
}

我不喜欢使用替换实例变量（Supersede Instance Variable）(404)，除非不得不使用。资源管理问题的潜在风险太大。不过，我在 C++ 中有时仍会使用它。我常常希望使用提取并覆盖工厂方法（Extract and Override Factory Method）(350)，但在 C++ 构造函数中无法做到这一点。出于这个原因，我偶尔会使用替换实例变量 (404)。

## 令人恼火的全局依赖案例

多年来，软件行业的人们一直在哀叹市场上可复用组件不够多。情况正在随时间改善；有很多商业和开源框架，但总的来说，其中许多并不是我们真正使用的东西；它们是我们用代码去使用的东西。框架通常管理应用程序的生命周期，我们编写代码来填补空白。我们可以在各种框架中看到这一点，从 ASP.NET 到 Java Struts。即使是 xUnit 框架也是如此。我们编写测试类；xUnit 调用它们并显示结果。

框架解决了许多问题，在启动项目时确实能给我们带来助力，但这并不是人们在软件开发早期真正期望的那种复用。旧式复用发生在我们找到某个类或某组类，想要在应用程序中使用，然后直接使用时。我们只需将它们添加到项目中并使用。能够常规地这样做固然很好，但坦率地说，如果我们不能从一个普通应用程序中随意抽出一个类，并在测试框架中独立编译它而无需做大量工作，那么即使想到那种复用，我们也是在自欺欺人（抱怨，抱怨）。

许多不同类型的依赖会使在测试框架中创建和使用类变得困难，但最难处理的一种是全局变量的使用。在简单情况下，我们可以使用参数化构造函数（Parameterize Constructor）(379)、参数化方法（Parameterize Method）(383) 和提取并覆盖调用（Extract and Override Call）(348) 来绕过这些依赖，但有时对全局变量的依赖如此广泛，以至于在源头处理问题更容易。我们在下一个示例中遇到了这种情况，这是一个 Java 应用程序中的类，用于为政府机构记录建筑许可。以下是其中一个主要类：

```java
public class Facility
{
    private Permit basePermit;

    public Facility(int facilityCode, String owner, PermitNotice notice)
        throws PermitViolation {
        Permit associatedPermit =
            PermitRepository.getInstance().findAssociatedPermit(notice);

        if (associatedPermit.isValid() && notice.isValid()) {
            basePermit = associatedPermit;
        }
        else if (notice.isValid()) {
            Permit permit = new Permit(notice);
            permit.validate();
            basePermit = permit;
        }
        else
            throw new PermitViolation(permit);
    }
    ...
}
```

我们想在测试框架中创建一个 Facility，因此首先尝试在测试框架中创建一个对象：

```java
public void testCreate() {
    PermitNotice notice = new PermitNotice(0, "a");
    Facility facility = new Facility(Facility.RESIDENCE, "b", notice);
}
```

测试可以正常编译，但当我们开始编写更多测试时，我们发现了一个问题。构造函数使用一个名为 PermitRepository 的类，并且需要用特定的许可集对其进行初始化，以便正确设置我们的测试。狡猾，狡猾。以下是构造函数中有问题的语句：

```java
Permit associatedPermit =
    PermitRepository.getInstance().findAssociatedPermit(notice);
```

我们可以通过参数化构造函数来绕过这个问题，但在这个应用程序中，这并非孤立案例。还有另外 10 个类具有大致相同的代码行。它出现在构造函数、常规方法和静态方法中。我们可以想象在代码库中花费大量时间来解决这个问题。

如果你学习过设计模式，你可能会将其识别为单例设计模式（Singleton Design Pattern）(372) 的一个示例。PermitRepository 的 getInstance 方法是一个静态方法，其作用是返回应用程序中可以存在的唯一 PermitRepository 实例。保存该实例的字段也是静态的，并且位于 PermitRepository 类中。

在 Java 中，单例模式是人们用来创建全局变量的机制之一。总的来说，全局变量是个坏主意，原因有几个。其中之一是不透明性。当我们查看一段代码时，最好能知道它可能会影响什么。例如，在 Java 中，当我们想要理解这段代码如何影响事物时，我们只需查看几个地方：

```java
Account example = new Account();
example.deposit(1);
int balance = example.getBalance();
```

我们知道账户对象可以影响我们传递给 Account 构造函数的东西，但我们没有传递任何东西。账户对象还可以影响我们作为参数传递给方法的对象，但在这种情况下，我们没有传递任何可更改的东西——它只是一个 int。这里我们将 getBalance 的返回值赋给一个变量，这实际上是这组语句中唯一应该受到影响的值。

当我们使用全局变量时，这种情况就颠倒了。我们可以查看 Account 这样的类的使用，却完全不知道它是否在访问或修改程序中其他地方声明的变量。不用说，这会使程序更难以理解。

在测试情况下，棘手的部分是我们必须找出一个类正在使用哪些全局变量，并为测试将它们设置为适当的状态。如果每次测试的设置不同，我们还必须在每次测试前这样做。这非常乏味；我已经在几十个系统上这样做以使它们可测试，而且这并不会变得更有趣。

回到我们常规安排的示例中：

PermitRepository 是一个单例。正因为如此，它特别难以伪造。单例模式的整个理念是使在应用程序中创建多个单例实例变得不可能。这在生产代码中可能没问题，但在测试时，测试套件中的每个测试在某种程度上应该是一个小型应用程序：它应该与其他测试完全隔离。因此，要在测试框架中运行包含单例的代码，我们需要放宽单例属性。以下是具体做法。

第一步是向单例类添加一个新的静态方法。该方法允许我们替换单例中的静态实例。我们将其命名为 setTestingInstance。

```java
public class PermitRepository
{
    private static PermitRepository instance = null;

    private PermitRepository() {}

    public static void setTestingInstance(PermitRepository newInstance)
    {
        instance = newInstance;
    }

    public static PermitRepository getInstance()
    {
        if (instance == null) {
            instance = new PermitRepository();
        }
        return instance;
    }

    public Permit findAssociatedPermit(PermitNotice notice) {
        ...
    }
    ...
}
```

现在我们有了这个 setter，可以创建一个 PermitRepository 的测试实例并设置它。我们希望在测试设置中编写类似这样的代码：

```java
public void setUp() {
    PermitRepository repository = new PermitRepository();
    ...
    // add permits to the repository here
    ...
    PermitRepository.setTestingInstance(repository);
}
```

引入静态设置器（Introduce Static Setter）(372) 不是处理这种情况的唯一方法。这里还有另一种方法。我们可以向单例添加一个 resetForTesting() 方法，如下所示：

```java
public class PermitRepository
{
    ...
    public void resetForTesting() {
        instance = null;
    }
    ...
}
```

如果我们在测试 setUp 中调用此方法（在 tearDown 中调用也是个好主意），我们可以为每个测试创建新的单例。单例会为每个测试重新初始化自身。当单例上的公共方法允许你在测试期间以各种方式设置单例状态时，此方案效果良好。如果单例没有这些公共方法，或使用了一些影响其状态的外部资源，则引入静态设置器（Introduce Static Setter）(372) 是更好的选择。你可以子类化单例，覆盖方法以打破依赖，并向子类添加公共方法以正确设置状态。

这可行吗？还不行。当人们使用单例设计模式（Singleton Design Pattern）(372) 时，他们通常将单例类的构造函数设为私有，并且有充分的理由。这是确保类外部无法创建另一个单例实例的最明确方式。

此时，我们在两个设计目标之间存在冲突。我们希望确保系统中只有一个 PermitRepository 实例，并且希望有一个系统，其中类可以独立测试。我们能同时拥有两者吗？

让我们回溯一下。为什么我们希望系统中只有一个类的实例？答案因系统而异，但以下是一些最常见的答案：

- 1. 我们在模拟现实世界，现实世界中只有一个这样的东西。某些硬件控制系统就是这样。人们为需要控制的每个电路板创建一个类；他们认为如果每种只有一个，那么它应该是一个单例。数据库也是如此。我们机构只有一组许可证，因此提供对其访问权限的东西应该是一个单例。
- 2. 如果创建了两个这样的东西，可能会出现严重问题。这在硬件控制领域也经常发生。想象一下意外创建了两个核控制棒控制器，程序的两个不同部分在互不相知的情况下操作同一组控制棒。

