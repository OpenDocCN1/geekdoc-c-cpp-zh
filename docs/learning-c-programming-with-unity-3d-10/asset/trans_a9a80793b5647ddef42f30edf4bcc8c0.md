

将 Object 转换为 int[] 就像 Numbers[i] as int[] 一样简单。如果不进行此转换，我们会得到以下错误：

```
Assets/Arrays.cs(15,31): error CS0266: Cannot implicitly convert type
'object' to 'int[]'. An explicit conversion exists (are you missing a cast?)
```

这假设一个对象正在尝试用作 int[]，正如声明 int[] Nums 所指示的那样，要做到这一点，我们需要使用 as int[] 转换。一旦 Nums 成为 int[] 数组，我们就可以将其作为常规数组使用。这意味着我们可以获取 Nums.Length 来启动另一个 for 循环。

```
int[] Nums = Numbers[i] as int[];
int items = Nums.Length;
for(int j = 0; j < items; j++)
{
```

此循环将开始下一个循环，打印存储在 Nums 整数数组中的每个项目。与之前一样，我们使用以下片段：

```
for(int j = 0; j < items; j++)
{
    int Num = Nums[j];
    print(Num);
}
```

此片段位于第一个 for 循环内部。使用此方法，我们可以获取存储在 Nums 数组列表每个索引处的每个数组中的每个项目。这看起来像是一大堆工作，但实际上都是必要的，一旦你习惯了处理数组所涉及的步骤，这就会变得驾轻就熟。

ArrayList 允许你存储任何种类的对象。要存储数组的数组，你需要使用 ArrayList。一开始看起来可能正确的做法可能如下所示：

```
Array Numbers = (primes, fibonacci, powersOfTwo);
int numArrays = Numbers.Length;
```

事实上，这在语法上是正确的，直觉可能会告诉你这没有问题。但是，Array 类在没有分配任何类型的情况下并未定义。但是，我们可以使用以下内容：

```
object[] Numbers = (primes, fibonacci, powersOfTwo);
```

这将每个 int[] 转换为一个对象，Numbers 现在是一个对象数组。在某种程度上，我们创建了与之前使用 ArrayList 时相同的东西；只是我们通过在花括号之间输入三个元素来定义了 Numbers 数组的长度。

为了澄清，我们可以同时将 foreach 迭代器与 ArrayList 和 int[] 数组一起使用。

```
ArrayList Numbers = new ArrayList(primes, fibonacci, powersOfTwo);
foreach (int[] Nums in Numbers)
{
    foreach(int n in Nums)
    {
        print(n);
    }
}
```

这与之前的版本在 Unity 3D 的 Console 面板中产生相同的输出；只是它短得多。重要的是要认识到第一个 foreach 语句包含 int[] Nums in Numbers，因为 Numbers 数组中的每个元素都是 int[] 数组类型。

### 6.17.3 探索

了解一个类能提供什么需要进行大量测试。例如，我们在 ArrayList 中看到了许多其他未使用的函数。我们看到了返回整数值的 Count。当列表在程序集浏览器中向我们显示 Count: int 时，这已被指示。但是，了解 ArrayList 中找到的其他函数是件好事。让我们选择 ToArray() : object[] 函数；这听起来很有用，但它有什么作用？更重要的是，我们如何发现？这里的步骤是一次测试各种功能。返回类型表明它正在给我们一个对象，所以让我们从这里开始。

```
ArrayList Numbers = new ArrayList(primes, fibonacci, powersOfTwo);
object thing = Numbers.ToArray();
print (thing);
```

这将以下输出发送到 Console 面板：

```
System.Object[]
UnityEngine.MonoBehaviour:print(Object)
Arrays:Start () (at Assets/Arrays.cs:14)
```

thing 显然是一个发送到 Console 输出面板的 System.Object[]。由此，我们了解到 thing 确实是一个 object[]，或者更确切地说是一个对象数组。我们能用它做什么？让我们更改此内容以匹配我们观察到的内容。

```
object[] thing = Numbers.ToArray() as object[];
print (thing.Length);
```

既然我们知道它是一个数组，让我们通过添加转换将其转换为适当的数组。现在 thing 返回一个长度。当我们按下 Play 游戏按钮时，我们会在 Unity 3D 的 Console 面板中收到 3。但这里发生了什么？请记住，之前我们必须使用 numbers.Count 来获取 ArrayList 的大小。现在我们处理的是常规数组，而不是 ArrayList。因此，如果我们需要使用数组而不是 ArrayList，这个函数可能会派上用场！值得知道。

这个小练习很重要；学习任何新语言的一部分是测试你在浏览类函数时发现的代码。程序集浏览器中列出的任何东西都有其存在的原因。在某个时刻，有人认为该函数是必要的，所以他或她添加了它。

### 6.17.4 把它们组合在一起

在构建游戏时，数组的一个重要用途是存储许多不同的对象并以协调的方式向它们发送命令。我们之前通过制作一排波浪状的立方体来做到这一点。但是，如果我们想要跟踪接近玩家的许多怪物，该怎么办？

我们首先需要做的是想出如何找到怪物。我们可以通过在生成它们时跟踪它们来做到这一点，但这意味着会有一种主控制器既生成它们又跟踪每一个怪物。

Unity 的 GameObject 类将前来解救。展开 MonoDevelop 中 Solution 面板中找到的 References 文件夹。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_419_0.png)

这将打开程序集浏览器，我们将在其中查找过去使用过的 GameObject 类。如果你滚动浏览 GameObject 类中找到的各种函数，我们会遇到几个包含单词 "find" 的不同函数。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_419_1.png)

也许我们可以发现这些函数的用法。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_420_0.png)

为了开始测试，我构建了一个包含一些立方体的简单场景。然后我创建了一个名为 Monster 的新 C# 类，并将其分配给每个立方体。我添加了一个灯光以便更容易看到事物。最后，我添加了一个地面立方体，这样除了空关卡中存在的虚无之外，还有东西可看。

我向 Main Camera 添加了一个新的 Example.cs 脚本，以便我们可以开始测试一些新的脚本想法。

要开始使用 GameObject.Find() : GameObject，程序集浏览器告诉我们它返回一个 GameObject。因此，在 Start () 函数中，我们将添加以下代码：

```
GameObject go = GameObject.Find("Cube");
print(go);
```

一旦我们添加了 Find 后的第一个括号，我们就会被提醒它正在查找一个字符串，该字符串是我们期望返回的 GameObject 的名称。让我们测试一下 "Cube"，因为我们正在使用的场景中似乎有很多立方体。请记住使用大写 C，因为场景中就是这么命名的。

将上述代码片段添加到 Start () 函数后，会在 Console 面板中产生以下输出。

```
Cube (UnityEngine.GameObject)
UnityEngine.MonoBehaviour:print (Object)
Example:Start () (at Assets/Example.cs:9)
```

这个输出看起来很有希望。因此，我们可以对刚刚找到的 Cube 做什么？我们的相机知道场景中有其他东西，这非常重要。如果怪物要找到玩家，他必须在代码中找到它。但是，相机找到了哪个 Cube 呢？

//Update is called once per frame
void Update ()
{
    GameObject go = GameObject.Find("Cube");
    Vector3 CubePosition = go.transform.position;
    Vector3 Up = new Vector3(0, 10, 0);
    Debug.DrawRay(CubePosition, Up);
}

我们将为此使用 Update () 函数。我已将代码从 Start () 函数移动到 Update () 函数，以便我们可以使用之前使用过的 Debug.DrawRay () 函数。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_421_0.png)

当我们运行游戏时，可以查看 Scene 面板，该面板将绘制 Debug 函数使用的 Gizmos。看起来它只是选择了 Hierarchy 面板中立方体列表顶部的第一个 Cube。这很可能是事实，但这不一定意味着它是场景中最近的 Cube。

我们如何找到离相机最近的 Cube 呢？我们想要一个所有立方体的列表，比较它们的距离，并选择距离值最小的立方体。这意味着我们想要场景中所有 Cube 的 GameObject 数组。

我们能找到的最接近的函数是 GameObject.FindGameObjectsWithTag()，它返回一个 GameObject[] 数组。因此，我猜这意味着每个 Monster 都需要分配一个 Monster 标记。在 Unity 3D 中，要创建新标记，请在场景中选择任何对象。在 Inspector 面板中，转到对象名称下方并选择 Add Tag...

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_421_1.png)

将打开以下 Tag Manager 面板。Tag Manager 也可以从 Edit 菜单访问：选择 Edit → Project Settings → Tags。

