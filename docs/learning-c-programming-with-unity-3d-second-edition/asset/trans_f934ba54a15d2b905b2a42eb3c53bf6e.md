
我们还可以将概念扩展到两个以上的维度。使用之前定义的 GameObjects，我们可以创建一个如下所示的 3D 数组：

```
GameObject[,] threeDimensions = new GameObject[4, 3, 2]
{
    { { a, b }, { c, d }, { e, f } },
    { { a, b }, { c, d }, { e, f } },
    { { a, b }, { c, d }, { e, f } },
    { { a, b }, { c, d }, { e, f } }
};
```

像这样通过代码填充每个值来生成更容易，但能够可视化 [4,3,2] 数组实际长什么样很重要。虽然有点不切实际，但这类数据结构在一般计算中很重要。除了视频游戏开发之外，多维数组在数据分析中变得更加重要。

大型数据库系统通常具有内部函数，可以以更合理的方式加速对数据数组的排序。当然，如果你正在考虑构建一个复杂的 RPG，那么多维数组可能会在你的角色物品和属性之间的关系中发挥作用。

## 5.11 列表数组

固定大小的数组很棒。当你创建一个带有 10 个索引的数组时，添加第 11 个分数或更多将需要重新考虑。你得回去修改代码以包含另一个索引。这至少可以说是非常低效的。这时列表数组就派上用场了。ArrayList 的初始化方式与更常见的固定大小数组略有不同。

```
ArrayList arrayList = new ArrayList();
```

ArrayList 是一个 C# 类，它具有用于构建列表的特殊函数，允许存储的值的数量发生变化。ArrayList 不设定为特定大小。与其不得不选择一个索引来放置值，不如我们只需使用 ArrayList 函数 Add(); 来增加 ArrayList 中对象的数量。此外，数组具有与之关联的类型。

像 int[] numbers 这样的数组只能存储一堆 int。ArrayList 可以存储任何多种对象类型。我们稍后会发现的另一个特性是，数组而不是 ArrayList 可以具有多个维度，例如 int[,] grid = new int[8,8]，它创建一个 8x8 的数组。ArrayList 不能这样使用。

ArrayList 的缺点在于我们无法预先填充列表。使用我们正在熟悉的固定大小数组，我们可以预先为每个索引分配值；例如，考虑以下内容：

```
int[] primeNumbers = new int[] { 1, 3, 5, 7, 11, 13, 17 };
```

我们知道此语句将在 Inspector 面板中以漂亮的 UI 展开显示七个数字。列表数组不允许这种行为，因为它需要先创建，然后在创建后填充。Unity 3D 允许我们为场景中的对象分配值的原因是场景文件。场景本身已添加到场景中的特殊数据或元数据。场景现在有特定的绑定，用于将你创建的数据与附加到对象的类关联起来。

要在更常见的 Windows 应用中模拟此功能，你需要创建一个存储特定设置的辅助文件。启动应用时，需要读取设置，然后在类实例化到场景时将其分配给类。Unity 3D 已为你完成了大部分特定绑定，这使你的游戏可以具有带有排列好的对象和每个对象独特设置的场景。

```
int i = 3;
arrayList.Add(i);
```

标识符继承 ArrayList 成员方法。Add 方法用于将值追加到 ArrayList 对象的末尾。上面的代码片段中的 arrayList 现在是一个带有一个项目的 ArrayList 类型。有了这个，我们就可以将 arrayList 用作对象。

```
Debug.Log(arrayList[0]);
```

如你所料，此语句将把 3 发送到 Console 面板。在实践中，ArrayList 类型通常用于将未知数量的对象收集到更易于管理的东西中。一旦我们收集到所需的对象，处理大量对象就会更容易。因此，如果房间里有 0 到 100 个僵尸，我们可以根据找到的僵尸数量采取不同的行为。如果我们想将 ArrayList 转换为常规数组，我们需要从 ArrayList 到数组进行一些复制。除了允许任何数量的对象之外，我们还可以在数组中使用任何多种类型。

## 5.11.1 基本示例

要观察 ArrayList 的用法，最好亲眼看到它运行；因此，我们将从 Unity 3D 中的 ArrayLists 项目开始。在场景中，我们可以有任意数量的立方体游戏对象。如果对象数量无法预先确定，我们希望使用 ArrayList 来存储它们的列表。

```
ArrayList arrayList = new ArrayList();
Object[] allObjects = FindObjectsOfType(typeof(Object));
foreach (Object o in allObjects)
{
    GameObject go = o as GameObject;
    if (go != null)
    {
        arrayList.Add(go);
    }
}
//initialize GameObjects Array
GameObject[] gameObjects = new GameObject[arrayList.Count];
arrayList.CopyTo(gameObjects);
foreach (GameObject go in gameObjects)
{
    Debug.Log(go.name);
}
```

上面的代码附加到 ArrayLists 游戏对象。此行为将场景中的所有内容添加到数组中。如果它是对象，则我们将其添加到数组中。之后，我们使用 foreach(Object o in allObjects) 遍历数组，这允许我们检查 allObjects 数组中的对象是否是 GameObject。此检查使用 GameObject go = o as GameObject; 完成，下一行检查转换是否有效。如果转换有效，则我们将对象添加到我们的列表数组 arrayList 中。这是使用我们之前使用的相同 arrayList.Add(go) 函数完成的。

遍历列表后，我们最终完成最后两个步骤。第一步是将常规 GameObject 数组初始化为 ArrayList 的大小。然后，我们需要使用 arrayList.CopyTo() 将 arrayList 复制到新初始化的 GameObject 数组中。

![](img/c2d973d966e3bd0374c67db0671bafd0_282_0.png)

最终结果是场景中每个游戏对象的 ArrayList。如果我们跳过检查 Object o 是否为 GameObject 的转换检查，则会得到无效转换错误。这仅在我们尝试将 arrayList 复制到 GameObject 数组时发生。我们可以在遍历中执行以下操作，以毫无问题地填充 arrayList。

```
foreach (Object o in allObjects)
{
    arrayList.Add(o);
}
```

此代码只是将 FindObjectsOfType() 找到的所有内容添加到 arrayList。这告诉我们 arrayList 忽略它正在填充的类型。要查看此 foreach 循环在做什么，我们可以使用以下修改：

```
foreach (Object o in allObjects)
{
    Debug.Log(o);
    arrayList.Add(o);
}
```

在这里，我们将每个 o 记录到控制台。我们得到的对象比你想象的多得多。在我创建的场景中，有 76 行不同的内容打印到 Console 面板。列表包括游戏对象以及添加到 ArrayList 的几十个其他对象；在此情况下太多，无法一一列举。常规数组一次只能容纳一种类型。而 GameObject[] 数组只能为每个索引分配 GameObject。

由于我们不一定知道最终列表中有多少个 GameObject，我们需要动态地将每个对象添加到 ArrayList，并等到不再发现新的 GameObject 可添加为止。列表遍历完成后，我们可以使用 arrayList 的最终计数（即 arrayList.Count）来初始化 GameObject 数组。ArrayList 有一个名为 CopyTo 的函数，旨在将其内容复制到固定大小的数组；因此，我们使用它来做到这一点，使用最后两条语句：

```
gameObjects = new GameObject[arrayList.Count];
// copy the list to the array
arrayList.CopyTo(gameObjects);
```

### 5.11.2 ArrayList.Contains()

ArrayList.Contains() 是 ArrayList 的静态函数。ArrayList 类型除了复制到数组之外，还有几个有用的函数。假设，我们向 ArrayLists 类添加一个 public GameObject SpecificObject;。然后我们可以将场景中的一个立方体拖到 Inspector 面板中的变量。

![](img/c2d973d966e3bd0374c67db0671bafd0_283_0.png)
