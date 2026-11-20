

## 6.21.3 类型别名

我们可以使用上述代码来代替 float，但 float 是起源于 C# 的命名惯例。因此，我们将遵循惯例，使用 float 而不是 System.Single，尽管 C# 两者都可接受。单词 float 源自 C# 早期的某人，他决定添加一个类型别名。我们可以使用 using 语句添加自己的类型别名。

```csharp
using UnityEngine;
using System.Collections;
using MyOwnIntType = System.Int16;
```

除了我们习惯在类顶部看到的指令外，我们还可以添加另一个 using 指令。添加 using MyOwnIntType，我们可以将其分配给 System.Int16；这将我们的标识符 MyOwnIntType 转换为 System.Int16。

```csharp
MyOwnIntType c = 1;
Debug.Log(c.GetType());
```

使用上述代码片段会产生以下控制台输出：

```
System.Int16
UnityEngine.Debug:Log(Object)
TypeCasting:Start () (at Assets/TypeCasting.cs:15)
```

因此，float 在 Unity 3D 的某个深处被分配给了 System.Single。我们不太可能找出使用 float 作为 Single 的惯例源自何处，但了解关键字是如何被分配的很重要。事实是，float 关键字，尽管在编程中已变得多余，仍然只是分配给 System.Single 的别名。同样，int 或 double 以及我们常用的其他关键字只是用于简化代码的别名。其他系统已使用 bigint、smallint 和 tinyint 等词将系统类型别名化，作为映射到整数值所持字节数的不同数量。因此，既然我们现在知道了类型的来源以及如何将一种类型转换为另一种类型，是时候将此知识付诸实践了。

## 6.21.4 装箱和拆箱

装箱是程序员在使用泛型容器来分配多种类型时使用的术语。一旦发现“盒子里装了什么”，我们就可以决定下一步做什么。当数据从变量中提取时，一旦你知道它是什么以及要如何处理它，你就“拆箱”了数据。

例如，我们可以获取场景中的所有对象并将它们放入数组 GameObject[] allObjects 中。这包括场景中的主摄像机和任何灯光，以及任何怪物、玩家和环境对象。如果你在列表中查找附带 Zombie 类的任何内容，然后可以获取带有 Zombie 组件的最近 GameObject 并对该特定对象执行任何操作。这将该 Zombie 从数组中拆箱，并允许你与其交互。

## 6.22 运算符重载

如果你想在将一个僵尸添加到另一个僵尸时执行特定操作，会发生什么？运算符，就像 C# 中的其他任何东西一样，可以添加额外功能。在处理新类时，我们需要使用我们认为合适的方法来管理数据。在大多数情况下，运算符重载应被视为有点像巫术。

```csharp
class Zombie
{
}
void Start ()
{
    Zombie a = new Zombie();
    Zombie b = new Zombie();
    Zombie c = a + b;
}
```

因此，这可能不是一种常见场景，但我们可能希望告诉游戏在我们想要将两个僵尸相加以制造第三个僵尸时该怎么做。比如说，我们的僵尸有一个伤害数值。

```csharp
class Zombie
{
    public int damage = 10;
}
```

有了这个值，如果我们将一个僵尸添加到另一个僵尸，我们可能希望将僵尸的伤害值相加。在这种情况下，如果场景中有僵尸 a 和 b，并且设计师决定让它们合并成一个更大的僵尸会很酷，我们可以通过一个函数将一个僵尸添加到另一个僵尸的过程。直觉上，我们可能希望使用运算符而不是函数。

```csharp
class Zombie
{
    public int damage = 10;
    public static Zombie operator + (Zombie a, Zombie b)
    {
    }
}
```

我们首先使用与访问器属性标识符相同的模式添加一个新函数。这次我们后面跟一个类型，在这里是 Zombie，然后是 operator +，以告诉 C# 我们打算重载 + 运算符。在我们使用的参数列表中，输入我们要重载的运算符的左侧和右侧。

在非数值类的类之间进行运算符重载的问题是可读性会下降。为了学习如何做到这一点，我们将忽略这一事实，但请考虑运算符重载是最好避免的事情。大多数时候，用于数字的运算符就足够了，应该保持原样。在处理你创建的类时，常见的数学运算符应该留给数字操作。

### 6.22.1 基本示例

在 OperatorOverloading 项目中，打开主摄像机上的 Example 组件，并在 MonoDevelop 中打开它。

```csharp
public static Zombie operator +(Zombie a, Zombie b)
{
    Zombie z = new Zombie();
    int powerUp = a.damage + b.damage;
    z.damage = powerUp;
    return z;
}
```

因此，我们的设计师决定我们需要将僵尸 a 的伤害值加到僵尸 b 的伤害值上，以产生僵尸 c 的伤害值。我们将满足请求所需的语句添加到 + 运算符重载函数中。首先创建一个要返回的对象，这满足 public static 关键字后推断的数据类型要求。

因此，一旦我们完成将 a 的伤害值加到 b 的伤害值上，我们就可以将新僵尸的 z.damage 设置为相加的结果。一旦我们完成所有添加行为，就可以将 z 返回到调用它的语句中。

在这种情况下，Zombie c = a + b；变量 c 现在获得我们重载的 + 运算符的结果。

```csharp
void Start ()
{
    Zombie a = new Zombie();
    Zombie b = new Zombie();
    Debug.Log(a.damage);
    Debug.Log(b.damage);
    Zombie c = a + b;
    Debug.Log(c.damage);
}
```

使用上述代码，我们会收到发送到控制台的以下调试信息：

```
10
UnityEngine.Debug:Log(Object)
OperatorOverloading:Start () (at Assets/OperatorOverloading.cs:18)
10
UnityEngine.Debug:Log(Object)
OperatorOverloading:Start () (at Assets/OperatorOverloading.cs:19)
20
UnityEngine.Debug:Log(Object)
OperatorOverloading:Start () (at Assets/OperatorOverloading.cs:21)
```

为了为应用运算符重载添加一些更有意义的上下文，我们将查看一个更有趣的示例。

```csharp
class Supplies
{
    public int bandages;
    public int ammunition;
    public float weight;

    public Supplies(int size)
    {
        bandages = size;
        ammunition = size * 2;
        weight = bandages * 0.2f + ammunition * 0.7f;
    }
}
```

如果我们有一个游戏中的标准物品——补给箱，我们可能希望有一种简单的方法将一个补给箱添加到另一个补给箱。在我们的代码中，当我们添加一个构造函数（其中包含一些数学运算，以根据补给箱中的物品自动计算重量）时，这变得相当有趣。这里我们从绷带和弹药中添加一些任意重量到补给箱的重量中。在 Supplies 构造函数设置好之后，我们将为 + 运算符添加一个行为。

```csharp
public static Supplies operator + (Supplies a, Supplies b)
{
    Supplies s = new Supplies(0);
    int sBandages = a.bandages + b.bandages;
    int sAmmunition = a.ammunition + b.ammunition;
    float sWeight = a.weight + b.weight;
    s.bandages = sBandages;
    s.ammunition = sAmmunition;
    s.weight = sWeight;
    return s;
}
```

这只是将 a 和 b 的内容组合在一起相加，并将新的 Supplies 对象设置为组合后的值。最后，我们返回新对象。

```csharp
void Start ()
{
    Supplies supplyA = new Supplies(3);
    Supplies supplyB = new Supplies(9);
    Supplies combinedAB = supplyA + supplyB;
    Debug.Log(combinedAB.weight);
}
```

如果我们创建两个 Supplies 对象的副本并将它们相加，我们会得到一个符合预期的最终结果。这与任何其他数学运算符一样按预期工作。以下代码也会产生预期的结果：

```csharp
Supplies supplyA = new Supplies(3);
Supplies supplyB = new Supplies(9);
Supplies combinedAB = supplyA + supplyB;
Debug.Log(combinedAB.weight);
Supplies abc = supplyA;
Supplies ab = supplyA + supplyB + combinedAB;
Debug.Log(abc.weight);
```

supplyA + supplyB 加上另一个 supplyA 和另一个 supplyB 的最终重量为 38.4 个重量单位。重载必须是静态的，因为这是一个在类级别作用域中作用于 Supplies 对象的函数。如果我们需要深入结构以获得添加绷带 C = bandageA+bandageB 的能力，我们需要为其创建一个带有自身运算符重载的类。

### 6.22.2 重载 *

我们不仅限于将一个类与另一个类进行重载。如上例所示，我们正在将补给添加到更多补给中。我们可以用数字重载我们的 Supplies 运算符 *。

```csharp
public static Supplies operator * (Supplies a, int b) {
    Supplies s = new Supplies(0);
    int sBandages = a.bandages * b;
    int sAmmunition = a.ammunition * b;
    float sWeight = a.weight * b;
```

