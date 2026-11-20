

如果函数期望的是类型 player 而不是对象 player，你会得到一个错误。这里有一个微妙的区别。对象的类型不是对象本身。然而，很难说出"这是类型 Child"而不是"Child"类对象。两者使用相同的单词，因此容易混淆。有一个函数可以获取对象的类型，并满足需要类型而非对象的函数。这就是 typeof(Child) 派上用场的地方。如果我们有对象 Child typeof(Child)，可以将 Child 放入 typeof() 函数中，并将其用作 Child 的类型，而不是类 Child。将 typeof(Child) 传递给 FindObjectsOfType() 函数，它将返回场景中每个 Child 实例的数组。我们可以将 Example.cs 作为一个 GameObject。ChildObject：用于追逐。为了不让我们混淆正在寻找的 Player 单词的哪个版本，我们应该非常清楚自己在寻找什么。

## 5.3.5 != null

在类作用域中为玩家添加一个 GameObject 变量。非空检查很重要。我们将在第 5.7.4 节中了解原因，但目前我们只需观察其最佳用法。

```
public class Example : MonoBehaviour
{
    public GameObject ChildObject;
    //other code...
}
```

然后，在 Start() 函数中，我们用以下代码完成代码：

```
void Start ()
{
    PianoCat famousCat = new PianoCat ();
    famousCat.PlayPiano ();
    famousCat.Meow ();
    Debug.Log (famousCat.Paws);
    GameObject [] gos =
    GameObject.FindGameObjectsOfType (typeof (GameObject)) as GameObject [];
    foreach (GameObject go in gos)
    {
        Debug.Log (go);
        Component comp = go.GetComponent (typeof (Child));
        if (comp != null)
        ChildObject = go;
    }
}
```

新增的部分是 if (comp != null)；我们的 ChildObject 是 comp 不为 null 时的那个 go 游戏对象。有时，像"component is not null"这样的短语是程序员思维方式特有的。他们的词汇起初可能看起来陌生，但很快就会习惯。当我们开始使用像"!= null"这样的小技巧时，我们就会开始理解为什么程序员经常似乎在使用他们自己的语言。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_205_0.png)

我们可以运行游戏，并检查 ChildObject 变量。我们会发现它是 Cube，如果检查一下，会发现挂有 Child.cs 的那个立方体正是我们要找的。!= null 常用于判断某物是否已被找到。当该物不为空时，你就找到了要找的东西。这是一个可应用于多种用途的有用技巧。

## 5.3.6 我们学到了什么

使用数据查找数据是编程中的常见任务。在 Unity 3D 中，我们有大量可用的函数，使得在场景中查找对象变得非常容易。当怪物追逐玩家时，我们需要一个简单的系统来让它们能够互相找到。

计算机不像我们一样使用感官。它们对游戏有另一种看法，无法与我们作为玩家所感知的世界相比。通过搜索数据和使用算法，计算机控制的角色需要一组不同的参数来运行。

从某种意义上说，计算机对游戏世界拥有完全的了解。计算机如何感知那个世界需要我们的指导。怪物理解其环境的能力取决于我们的代码。

## 5.4 实例化

C# 以及许多类 C 编程范式的一个重要特性是将类用作变量。当我们将类用作变量时，它会被创建为一个新对象。其中一些类是值类型，这意味着函数本身可以用于赋值给变量，且许多类被用作值。将类用作本身就是一个值的对象，是面向对象编程的核心。

要使用类或对象变量，我们通常需要创建类的新实例。实例化基本上就是为更复杂的数据类型的类在内存中创建空间。我们以与为更简单的数据类型创建变量相同的方式来做这一点。但是，在向此类变量赋值时，我们需要稍微改变一下做法。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_206_0.png)

Vector3 类位于 UnityEngine 库的核心部分。我们还可以通过双击 MonoDevelop 解决方案面板中的 UnityEngine.dll 来查看 UnityEngine 库中还有什么内容。这将打开程序集浏览器。在其中，你会找到 UnityEngine.dll，然后可以展开它以查看 DLL 的内容。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_207_0.png)

再次展开它并向下滚动；你会发现内容按字母顺序排列，以便于查找。展开 Vector3 类以显示其内容；你会在 Vector3 类内部找到许多其他对象。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_207_1.png)

不要让这些信息的喧嚣让你困惑。我们只需要处理其中一小部分对象就可以开始了。之后，我们将能够浏览每个 DLL 中的类，并寻找可以包含在代码中的类。

### 5.4.1 类初始化

之所以不需要为 int 或 bool 创建实例，是因为它们是系统库中内置的类型。我们也可以为自己的游戏创建自定义类型。没错，我们可以发明新的数据类型。例如，你需要一个玩家类型和一个怪物类型。对于这些新类型，我们希望存储它们的生命值，可能还有弹药状态。这些信息可以是任何值；不过，它们通常是 int 或 float。当然，为了存储玩家在世界中的位置，我们需要包含一个 Vector3，这表明一个类型可以包含许多其他非原始类型。最终，游戏中的一切都将拥有自己的类和类型。

在 C# 中，内置类型不需要构造函数。当我们在本章后面开始实例化对象时，将会介绍构造函数。旧式平凡数据类型（PODs）不仅包括内置类型，还包括结构体和数组。该术语源自 C++ 标准委员会，用于描述 C 和 C++ 之间相似的数据类型。该术语可以扩展到共享相同 POD 类型的 C#。

### 5.4.2 new

new 关键字用于创建类的新实例。某些用于赋值给变量的数据类型不需要 new 关键字。例如，当你声明一个 int 时，只需将其设置为一个数字，如 int i = 7;。此声明会在内存中为名为 i 的 int 创建空间，然后将 i 的值设置为 7。但是，对于更复杂的数据类型，如向量，你需要提供三个不同的 float 值。Unity 3D 将 3D 向量称为 Vector3，因为其中存储了三个值：x、y 和 z。

注意：Unity 3D 还具有 Vector2 和 Vector4 类型。它们的实例化方式与 Vector3 相同，但用途更具体。Vector2 只有 x 和 y 值；Vector4 在 x、y 和 z 之后有一个额外的向量 w。通常，在 3D 空间中，你只需要一个 Vector3，但当处理称为四元数的东西时，你需要向量中的额外第四个数字；我们将在稍后介绍这一点。

请记住，声明变量以类型开头，后跟要分配给变量的名称。通常，你会以类似 Vector3 SomeVector; 的内容开始。区别在于向变量赋值。为此，我们以 new 关键字开头，后跟 Vector3 的初始化。

### 5.4.3 构造函数

为了跟进，我们将使用 ClassObject Unity 3D 项目并在 MonoDevelop 中检查 Example.cs 文件。构造函数在使用派生自对象类的变量类型时，会增加一个额外但必要的步骤。对于许多类，有不同的方式可以使用构造函数进行初始化。大多数初始化可以在没有任何参数的情况下完成，如以下示例所示。

```
void Start ()
{
    Vector3 vector = new Vector3();
}
```

类型后面的一对括号指的是构造函数，即在创建实例时可用于构建实例的一组参数。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_208_0.png)

