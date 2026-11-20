

## 5.12.1 基本示例

要观察 `ArrayList` 的使用方法，最好亲眼看到它实际运行；因此，我们将从 Unity 3D 中的 ArrayLists 项目开始。在场景中，我们可以有任意数量的立方体游戏对象。如果对象的数量无法预先确定，我们希望使用 `ArrayList` 来存储它们的列表。

```
using UnityEngine;
using System.Collections;
public class MonoBehaviour {
    //store all the game objects in the scene
    public GameObject[] AllGameObjects;
    //Use this for initialization
    void Start () {
        //create an array of an undetermined size and type
        ArrayList aList = new ArrayList();
        //create an array of all objects in the scene
        Object[] AllObjects =
        GameObject.FindObjectsOfType(typeof(Object)) as Object[];
        //iterate through all objects
        foreach(Object o in AllObjects)
        {
            //if we find a game object then add it to the list
            GameObject go = o as GameObject;
            if(go != null)
            {
                aList.Add(go);
            }
        }
        //initialize the AllGameObjects array
        AllGameObjects = new GameObject[aList.Count];
        //copy the list to the array
        aList.CopyTo(AllGameObjects);
    }
}
```

上述脚本附加在散落的立方体对象中的相机上。此行为将场景中的所有内容添加到数组中。如果是对象，则将其添加到数组中。之后，我们使用 foreach (Object o in AllObjects) 遍历数组，这允许我们检查 AllObjects 数组中的对象是否是 GameObject。此检查使用 GameObject go = o as GameObject 完成，下一行检查转换是否有效。如果转换有效，则将对象添加到我们的数组列表 alist 中。这是使用我们之前使用的相同 aList.Add() 函数完成的。

遍历列表后，我们最后需要执行两个步骤。第一步是将常规 GameObject 数组初始化为 ArrayList 的大小。然后，我们需要使用 aList.CopyTo() 将 aList 复制到新初始化的 GameObject 数组中。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_268_0.png)

最终结果是场景中每个游戏对象的 ArrayList。如果跳过检查 Object o 是否为 GameObject 的转换检查，则会出现无效转换错误。这仅在尝试将 alist 复制到 GameObject 数组时发生。我们可以在遍历中执行以下操作，以无任何问题地填充 alist。

```
//iterate through all objects
foreach(Object o in AllObjects)
{
    alist.Add(o);
}
```

此代码只是将 GameObject.FindObjectsOfType() 找到的所有内容添加到 ArrayList alist 中。这告诉我们 alist 忽略正在填充的类型。要查看此 foreach 循环在做什么，我们可以使用以下修改：

```
//iterate through all objects
foreach (Object o in AllObjects)
{
 Debug.Log(o);
 alist.Add(o);
}
```

在这里，我们可以看到控制台。我们得到的对象比你想象的多得多。在我创建的场景中，控制台面板打印了 76 行不同的内容。列表包括游戏对象，还有许多其他对象被添加到 ArrayList 中，数量太多，无法在此一一列举。常规数组一次只能容纳一种类型。而 GameObject[] 数组只能为每个索引分配 GameObject。

由于我们不一定知道最终列表中有多少个 GameObject，我们需要动态地将每个对象添加到 ArrayList 中，并等到不再发现新的 GameObject 可添加为止。列表遍历完成后，我们可以使用 alist 的最终计数（即 alist.Count）来初始化 GameObject 数组。ArrayList 有一个名为 CopyTo 的函数，旨在将其内容复制到固定大小的数组，因此，我们使用它来完成此操作，最后两条语句如下：

```
//initialize the AllGameObjects array
AllGameObjects = new GameObject[alist.Count];
//copy the list to the array
alist.CopyTo(AllGameObjects);
```

## 5.12.2 ArrayList.Contains()

ArrayList.Contains() 是 ArrayList 的静态函数。ArrayList 类型除了向数组添加元素外，还有几个有用的函数。假设我们向 ArrayList 类添加一个 public GameObject SpecificObject；然后我们可以将场景中的一个立方体拖到 Inspector 面板中的变量。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_269_0.png)

现在，我们有一个对象和一个已填充的数组列表。这允许我们在数组列表中搜索该对象。

```
if (alist.Contains(SpecificObject))
{
    Debug.Log(alist.IndexOf(SpecificObject));
}
```

我们可以使用两个不同的数组列表函数。第一个是 Contains()，第二个是 IndexOf()。Contains() 函数搜索数组列表，如果找到对象则返回 true，如果对象不在列表中则返回 false。IndexOf() 函数返回找到 SpecificObject 的索引。因此，如果数组列表中特定对象位于索引 12，则上述 Debug.Log 返回 12。

## 5.12.2.3 Remove

脚本所在组件的对象通过 this.gameObject 或简写为 gameObject 找到。因此，我们可以使用 Remove() 函数从列表中移除正在搜索的对象。实现此行为的语句如下：

```
if (alist.Contains(gameObject))
{
    alist.Remove(gameObject);
}
```

此语句减小数组列表的大小，并移除附加了数组列表组件的主相机。移除相机后，复制的数组中现在只有立方体。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_270_0.png)

如果目标是筛选场景中的特定对象，则数组列表是一个很好的“网”，可以用来装载你需要的数据类型。如果你事先不知道将找到多少个对象，那么数组列表是一个有用的实用类，允许进行一些有趣的技巧。因此，我们已经了解了如何在数组列表中移除和查找对象，但我们不必止步于此。

## 5.12.4 Sort and Reverse

让我们将 public int[] messyInts = {12, 14, 6, 1, 0, 123, 92, 8}; 添加到类作用域中。这应该出现在 Inspector 面板中，我们可以看到 messyInts 确实是一组杂乱的整数。要将 messyInts 复制到新的 ArrayList 中，我们使用 AddRange()。

```
ArrayList sorted = new ArrayList();
//this adds the messyInts to the new ArrayList
sorted.AddRange(messyInts);
//command to sort the contents of the ArrayList
sorted.Sort();
//puts the new sorted list back into the messyInts array
sorted.CopyTo(messyInts);
```

将上述代码添加到 Start() 函数后，运行游戏时会得到以下结果。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_271_0.png)

数组的元素已排序，从最小到最大。排序函数是一个经过良好优化的排序函数。你可能会期望来自我们一直在使用的 C# 库的资深计算机科学家的工作成果。如果我们想反转数字排序的顺序，则可以使用 sorted.Reverse() 函数。

```
ArrayList sorted = new ArrayList();
sorted.AddRange(messyInts);
sorted.Sort();
sorted.Reverse(); //flips the array list over
sorted.CopyTo(messyInts);
```

重新排列一些数字很棒，但如果场景中没有与数值相关联的对象，这些数字本身的价值不大。Sort() 函数适用于简单情况，即排序的数据与数组之外的任何特定事物都没有关联。但是，如果我们想要比较场景中的 GameObject，可能需要做一些更有用的事情。

## 5.12.5 我们学到了什么

创建自定义排序系统需要一些新概念，我们尚未接触到。创建我们自己的排序系统需要一种称为接口的特定类类型。我们可以以多种不同的方式使用这个类，并利用 C# 库背后的强大功能。

数组列表会带来性能问题。我们可以简单地使用 `MyArrayList.Add(someObject)` 将对象添加到 ArrayList 中，这很容易。当我们需要查看数组列表中包含的内容时，就会开始出现一些问题。

正如本章开头所提到的，我们没有发现如果使用以下代码会发生什么。

```
ArrayList alist = new ArrayList();
alist.Add(123);
alist.Add("strings");
```

上述代码片段存在问题。如果我们假设 ArrayList 只包含数字，那么将 123 乘以 "strings" 会导致错误。当然，我们无法将这两种非常不同的类型相乘。我们需要使用一些技巧来检查是否允许将 ArrayList 中的两个对象相乘。首先，我们会检查两者是否确实是数字，如果是，则可以继续执行乘法语句。如果不是，则必须找到另两个是数字的对象，否则会出现错误。

这个过程需要时间，如果数组列表很大，那么我们将花费大量时间来检查对象类型。如果使用常规数组，我们可以确定数组中的每个对象都是相同的类型，或者可能是 null。在列表中检查每个对象是否为 null 是一个额外步骤。减少函数需要执行的步骤数量将加快函数速度，代码运行会更快。

在处理数组时，我们可能需要将一个数组放入另一个数组中。数组中的每个数组可以有不同的大小。假设数组 A 长度为 10 个元素。在 A[0] 处，你可以创建另一个数组 B，例如长度为 3 个元素。如果 A 的每个索引大小不同，那么你创建了所谓的锯齿数组。

## 5.13 字符串

字符串是字母的集合。C# 没有单词的概念，因此字符串只不过是一组无意义的字母。使用字符串时，重要的是要记住其中存储的数据不像单词。

### 5.13.1 声明字符串

基本上，字符串通过使用 `"` 或 `'` 运算符呈现给计算机。字符串在某种程度上像数组一样，因此我们将在查看数组后再讨论字符串。之后，当我们开始命名 GameObject 时，字符串会变得更有用一些。

字符串可用作用户名，如果你想在角色扮演游戏中与角色对话时将其用于对话窗口，它们也会很有用。能够处理字符串是许多通用编程任务中有用的技能。

#### 5.13.1.1 基本示例

让我们从 Unity 3D 中的 Strings 项目开始，打开 Assets 文件夹中的场景。

```
string s = "Something in quotes";
```

