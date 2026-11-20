

## 7.14 泛型

当你创建一个新数据结构时，你正在为新数据创建严格的组织和命名。当你需要对该结构进行小修改以适应多个任务时，这就会开始出现问题。随着项目变得更加复杂，你的数据也会变得更加复杂。

幸运的是，从 C# 2.0 版本开始，引入了泛型来使数据流更加顺畅。在 Unity 3D 中，我们习惯于使用以下语法进行强制转换，其中 (float) 将 int 1 转换为预期类型以赋值给 f。

```
void Start ()
{
    float f = (float)1.0;
    Debug.Log(f);
}
```

当然，如果我们从一开始就使用正确的类型进行赋值，通过使用 1.0f 来表示我们使用的是 1.0 作为 float 而不是 double，就可以避免这种情况。虽然 int 和 float 之间有许多自动转换，例如，但并非所有转换都能为你完成。

当面临为不同需求创建不同数据结构时，你最终会得到越来越多的新数据类型。这会导致越来越多的数据不匹配。新数据类型会削弱你的对象从其他对象继承的能力；因此，我们失去了面向对象编程语言的强大功能。

我们创建的所有数据形式都基于 Object 类，因此我们能够使用 Object 作为共同基础来对它们进行强制转换。但是，当强制转换不正确或不知道将值转换为什么类型时，我们会遇到问题。这就是类型安全编程语言的问题；使用对象是一种不幸的权宜之计，我们应该有更好的方法，以确保我们不会遇到数据不匹配的问题。

有一种方法可以使你的数据更加灵活，为此我们需要泛型类型。

### 7.14.1 泛型函数

既然我们已经查看并使用了委托和 lambda 表达式，泛型现在终于有意义了。泛型允许函数遵循 C# 的类型安全特性，但也允许你假装它不那么重要。在构建涉及各种怪物的游戏时，我们可以相当轻松地使用一个系统来组织游戏中使用的各种物品。如果我们要在没有泛型的世界中思考，我们就不得不为存储和分类物品和怪物制作几个不同的系统。

泛型由一个函数后跟一个标识符表示，用于指示函数中预期的类型。

#### 7.14.1.1 基本示例

```
using UnityEngine;
using System.Collections;
public class Generics : MonoBehaviour
{
    public void log<T>(T thing)
    {
        string s = thing.ToString();
        Debug.Log(s);
    }
}
//Use this for initialization
void Start ()
{
    log(9);
    GameObject g = new GameObject("My name is mud");
    g.log(g);
}
//Update is called once per frame
void Update ()
{
}
}
```

上面的代码会产生一个漂亮的日志，记录了放入其中的内容。

```
9
My name is mud (UnityEngine.GameObject)
```

我们能够在 log<T> 函数中同时使用 int 和 GameObject。函数 log<T>(T thing)，其中 T 表示类型的占位符，接受 int 和 GameObject。如果没有 <T>，这对于各种其他数据类型将如何工作呢？让我们看看一个简单的修改，它会立即创建大量额外的工作。

```
public void logInt(int thing) {
    string s = thing.ToString();
    Debug.Log(s);
}
```

假设我们为 int 类型编写了一个 logInt；它可能看起来像上面的代码。在 Start() 函数中，我们可以尝试使用以下语句：

```
void Start () {
    logInt(8);
    logInt(5.0);
}
```

第一个 logInt(8) 会通过，但是 5.0 是 double，Unity 3D 会迅速告诉我们做错了。

```
Assets/Generics.cs(19,17): error CS1502: The best overloaded method match for 'Generics.logInt(int)' has some invalid arguments
Assets/Generics.cs(19,17): error CS1503: Argument '#1' cannot convert 'double' expression to type 'int'
```

好吧，logInt 不喜欢在 int 中混入 double；这很公平；我们现在应该知道不要混合类型了。没有泛型，我们就得为每个可以转换为字符串并记录到控制面板的类型编写不同的函数。尝试这样做将是巨大的时间浪费，最好也只是不切实际。多亏了 <T>，我们不需要这样做。

#### 7.14.1.2 为什么是 T？

我们使用标识符 'T' 来表示函数中预期在其他地方重复使用的类型。这只是一个约定，而不是严格的规则。我们可以打破约定，用另一个类型标识符再次编写相同的函数，从而打破传统训练有素程序员的大脑。

```
public void log<LOL>(LOL cat) {
    Debug.Log(cat.ToString());
}
```

这完全可以工作，但几乎不合适。T 纯粹是一个约定，自首次实现以来一直沿用。这有点像 for 循环总是使用 for (int i; i < 10; i++) 来教学；在这种情况下，int i 似乎很合适。

因此，在这种情况下，泛型类型 T 似乎很匹配。与数学中的许多内容不同，编程中使用的字母内在意义要少得多。如果情况不是这样，那么我们就需要更多的字母。因此，最终，坚持使用 T 约定会让任何其他程序员更容易理解你想要做什么。

应用案例通常需要特定的原因，在这种情况下找不到其他解决方案。创建和分配委托通常被避免，因为需要为相同的函数调用编写特定代码的性质不常见。然而，这正是匿名表达式被使用的全部原因。

偶尔，当你有几个类相互继承行为时，你会希望一个类在调用函数时与其他类有不同的反应。将木桩刺入吸血鬼的心脏对僵尸有非常不同的效果。对两者都调用相同的 OnStakedThroughHeart() 函数应该导致执行不同的代码。

通常，你只希望僵尸和吸血鬼都使用一个包含 OnStakedThroughHeart 事件的接口；然而，你的玩家角色可能不一定在乎他正在将桩子的尖端推入哪种怪物体内。问题就在这里。运行玩家的代码可能不想检查每种类型并根据遇到的不同类型决定该做什么。

### 7.14.2 使用泛型函数

泛型类型的一个好处是，你可以编写自己的数据类型，例如吸血鬼或僵尸，用作泛型类型。首先，我们将构建一个简单的僵尸类。之后，我们将查看使用泛型函数在两个变量之间交换数据。本应是一个简单的任务，然后证明是我们迄今所学知识的一个有趣用途。我们将从泛型函数开始，然后观察它如何用于多种数据类型。

```
public void swap<T>(ref T a, ref T b)
{
    T temp = b;
    b = a;
    a = temp;
}
```

在你的代码中创建一个如上所示的简单泛型函数。我们有一个名为 swap<T> 的函数，其中 T 可以是任何类型的数据。我们使用 ref T 来表示我们直接引用参数列表中使用的变量中存储的数据，而不是对其进行副本。然后我们创建一个 T temp 来保存 b 的值。之后我们告诉 b 采用存储在 a 中的值。然后我们告诉 a 采用本地存储在 temp 中的值。以下是函数在使用时的样子。

```
// Use this for initialization
void Start ()
{
    int first = 1;
    int second = 2;
    Debug.Log(first);
    Debug.Log(second);
    swap(ref first, ref second);
    Debug.Log(first);
    Debug.Log(second);
}
```

这会打印出 1 和 2，然后在应用交换后打印出 2 和 1。为了解释这里发生了什么，first 被赋值为 1，然后 second 被赋值为 2。从那里我们将它们的值发送到 Unity 的控制面板以检查它们的值；如预期，我们得到一个 1 后跟一个 2。然后我们应用 swap(ref first, ref second)；它交换存储在 first 和 second 中的值。当我们再次将 first 和 second 记录到控制面板时，值返回为 2 和 1。在不对 swap 泛型函数进行任何额外更改的情况下，我们被允许对 Start () 中的代码进行一些更改，并观察与字符串相同的行为。

```
void Start ()
{
    string first = "one";
    string second = "two";
    Debug.Log(first);
    Debug.Log(second);
    swap(ref first, ref second);
    Debug.Log(first);
    Debug.Log(second);
}
```

这会将 one 和 two 后跟 two 和 one 发送到控制面板，正如你所期望的那样。为了使这更有趣，我们将创建我们自己的数据形式。

```
public class zombie
{
    private string Name;//store the zombies name
    //constructor to assign a name on creation.
    public zombie(string name)
    {
        Name = name;
    }
    //override the ToString() command by
    //returning the zombies name instead of its type.
    public override string ToString()
    {
        return Name;
    }
}
```

创建一个新的僵尸类来存储 Name 变量。为此，我们需要一个带有 string 参数的构造函数来接受僵尸名称。然后，为了使类在转换为字符串时返回更有用的值，我们将通过返回僵尸的名称而不是其类型来重写 ToString() 函数。

```
void Start ()
{
    zombie first = new zombie("stubbs");
    zombie second = new zombie("jackson");
    Debug.Log(first);
    Debug.Log(second);
    swap(ref first, ref second);
    Debug.Log(first);
    Debug.Log(second);
}
```

现在，对 Start () 函数进行简单的修改，如上述代码所示，将在控制面板中打印出 stubbs 和 jackson，然后是 jackson 和 stubbs。这引发了一些关于 <T> 工作原理的问题。当我们混合数据类型时会发生什么？

