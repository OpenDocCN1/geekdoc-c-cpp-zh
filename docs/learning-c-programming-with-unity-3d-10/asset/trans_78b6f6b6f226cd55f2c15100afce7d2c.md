

GameObject yObj = (GameObject)y;
Vector3 tPos = Target.transform.position;
Vector3 xPos = xObj.transform.position;
Vector3 yPos = yObj.transform.position;
float xDistance = (tPos - xPos).magnitude;
float yDistance = (tPos - yPos).magnitude;
if (xDistance > yDistance)
{
    return 1;
} else if (xDistance < yDistance)
{
    return -1;
} else
{
    return 0;
}
}
}

上述代码添加了 Target GameObject 以及一些数学运算，用于检查对象 x 到 Target 的距离和对象 y 到 Target 的距离。一旦找到这两个值，我们就进行比较。如果到第一个对象的距离更大，则返回 1；如果更小，则返回 -1。如果这两种情况都不满足，则返回 0，推断 x 和 y 相等。

ArrayList.Sort() 函数使用不同的 -1、1 和 0 值来移动它正在比较的对象。1 表示将 x 对象在数组中向上移动一位，-1 表示向下移动一位，最后 0 表示不移动任何对象。在底层，Sort() 使用通常被称为快速排序算法的算法。

## 7.9.5 使用 IComparer

在 Example 组件中，我们将以下代码添加到 Update() 循环中：

```csharp
public GameObject[] SortedByDistance;
void Update ()
{
    ArrayList ObjectList = new ArrayList ();
    GameObject[] Objects = GameObject.FindObjectsOfType (typeof(GameObject)) as GameObject[];
    foreach (GameObject go in Objects)
    {
        ObjectList.Add (go);
    }
    DistanceComparer dComparer = new DistanceComparer ();
    dComparer.Target = this.gameObject;
    ObjectList.Sort (dComparer);
    SortedByDistance = new GameObject[ObjectList.Count];
    ObjectList.CopyTo (SortedByDistance);
}
```

在上述代码中，我们创建 DistanceComparer 对象的新实例。然后将附加了 Example.cs 组件的 gameObject 分配给 Target 对象。这为接口提供了一个引用，用于比较 ArrayList 中的对象。

一旦分配了 Target，我们就可以在参数列表中将 dComparer 与 ObjectList.Sort() 一起使用。这告诉排序使用你的新 IComparer 算法来执行工作。然后返回另一个按距离排序的数组。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_515_0.png)

SortedByDistance 数组现在不是按场景中的顺序重新排列，而是按距离排序！非常快速且简单。

## 7.9.6 我们学到了什么

本章已经包含了大量材料。我怀疑你并不急需吐司或大脑，但至少我们知道可以给我们的角色提供这个选项。接口有点像承诺，要重用接口中创建的相同标识符和相同签名。这确保了每个使用相同接口的类都能获得相同的实现。最好尽可能少地定义接口。为了说明，你不应该实现 `IMeleePack` 接口和 `IShieldPowerup` 接口。应该实现的是 `IPickup` 接口。`IPickup` 将涵盖玩家可以拾取的任何东西。同样，`IWeapon` 可以涵盖任何射击、需要持有弹药以及武器用途的任何东西。`IPickup` 可以存储增加弹药、生命值、护甲或其他任何内容的信息。实现 `IPickup` 接口的类可以决定增加哪些内容，从而在拾取物品时调整一个或所有属性。当我们研究游戏设计模式时，稍后将介绍一些常见的设置。目前，请尝试自己思考你将实现哪种类型的接口。

## 7.10 重新探讨类构造函数

接口提供了一种系统，以确保以特定方式与类进行交互。当我们开始构建更复杂的类时，需要使用一种机制来确保类的一致创建。当我们开始制作一个僵尸生成并追逐玩家的游戏时，我们可能会从单一僵尸类型开始。稍后我们可能会为了更多多样性而改变这一点。修改摧毁僵尸所需的伤害量或更改其大小、形状和模型，都需要根据特定参数进行修改。如果你在团队中工作，你需要确保你编写的类被一致地创建。如果你允许一个程序员直接设置生命值，而另一个程序员修改护甲，那么你可能会在两个怪物之间得到一些意外行为。

可以通过在首次创建怪物时使用构造函数来缓解这个问题。你设置一组特定的参数，这些参数必须用于正确创建僵尸。

类构造函数用于设置实例化新僵尸所需的初始参数集。

### 7.10.1 基本示例

在 ClassConstructorsAgain 项目的以下代码示例中，找到类 Example 并创建一个名为 MyClass 的子类。在 MyClass 中有一个私有字符串 name；它不能直接从类外部访问。在 MyClass 声明中有一个公共函数 MyClass(string n)，它接受一个字符串参数。当类声明中有一个与类名匹配的标识符的函数时，该函数就成为类的构造函数。

```csharp
using UnityEngine;
using System.Collections;
public class Example : MonoBehaviour
{
    //sub class declaration
    public class MyClass
    {
        //sub-class string called name
        private string name;
        //function with same identifier as class name
        public MyClass(string n)
        {
            //assigns the internal name to string n
            name = n;
        }
    }
    void Start ()
    {
        //uses the class constructor, names the class bob
        MyClass mc = new MyClass("bob");
    }
}
```

无需太多工作，我们就可以标准化类，要求在使用 new 关键字实例化类时提供一个名称。如果你尝试使用 MyClass mc = new MyClass(); 在没有名称的情况下创建类，你会得到以下错误：

> Assets/Example.cs(20,43): error CS1729: 类型 'Example.MyClass' 不包含接受 '0' 个参数的构造函数

这告诉你，你实例化类的方式与类预期的实例化方式不同。要正确实例化此类，你需要提供一个字符串来分配给类的 name 变量。使用函数重载，我们可以为类构造函数创建多个签名。

```csharp
public class MyClass
{
    private string name;
    public MyClass(string n)
    {
        name = n;
    }
    public MyClass(int n)
    {
        name = n.ToString();
    }
}
```

此代码片段有两个公共 MyClass() 构造函数版本。第二个接受一个 int 参数，然后在将其分配给私有字符串 name 之前将其转换为字符串。这允许我们使用以下代码创建新的类实例。

```csharp
void Start ()
{
    MyClass mc = new MyClass(3);
}
```

如果我们使用此代码创建一个类并使用数字作为其名称，它会将 3 分配给其名称作为字符，而不是 int。将此付诸实践，我们可以创建一些更有趣的构造函数。

### 7.10.2 何时创建新类

在使用类几章之后，你可能会开始想知道你需要多频繁地编写新类。老实说，你可能会比预期更频繁地这样做。在类中嵌套类通常有助于组织和控制较大类中的数据，这些类需要一次管理多个事物。

例如，我们可能会考虑为横向卷轴射击游戏创建一个无限跑步机。我们可以从跑步机管理器开始这项任务，它会创建、移动和销毁需要滚动的元素。它创建的每个对象都应该在跑步机的参数内管理自己的定位。

我们应该有两个不同的嵌套类吗？或者也许应该创建两个新类？

实际上，我们想得太远了。我们应该一次专注于一件事。在我们的类创建后，只有当它增长到超过合理数量的函数和字段时，才需要将其移动到新文件。让我们从头开始，一步步思考。让我们为 TreadmillManager 构建一个 Obstacle 类的开头。

```csharp
using UnityEngine;
using System.Collections;

public class TreadmillManager : MonoBehaviour
{
    class Obstacle
    {
        GameObject obstacle;
    }
    private Obstacle[] obstacles;
    public int ObstacleCount = 10;
    //Use this for initialization
    void Start ()
    {
        obstacles = new Obstacle[ObstacleCount];
        //creates a new array of the size requested
        for (int i = 0; i < ObstacleCount; i++)
```

