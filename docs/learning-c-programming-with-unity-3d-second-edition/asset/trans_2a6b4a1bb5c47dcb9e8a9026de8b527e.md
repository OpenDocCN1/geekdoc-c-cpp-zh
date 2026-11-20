

这会显示文件在每次更改时的哈希 ID。当你想要选取文件的特定版本时，知道要用于检出文件的特定哈希将会有所帮助。

### 8.4.3 我们学到了什么

一旦所有合并都已完成，并且你已测试代码以确保一切仍按预期工作，就可以将你的更改推送回服务器了。此时，最好提醒你的同行程序员在做太多其他更改之前先获取最新版本。

沟通仍然是解决代码冲突的最佳方式。确保你的代码集成良好需要与每个人交谈，以确保你的更改不会覆盖他人正在处理的内容。每个人都有自己的编码风格。C# 足够灵活，可以让不同的理念协同工作。

熟悉 git 很重要。即使在独立工作时，使用 Git 在每个步骤中也大有帮助。太多时候，“这几分钟前还能用；我弄坏了什么？”这句话可以通过将文件恢复到之前的版本来解决。使用带哈希的 checkout 可以节省大量时间。Git diff 可以显示签入之间的更改，因此如果你在特定哈希处签出特定文件：

```
alex@kita:Buggy MINGW64 ~/Documents/BookContents/Chapters/Chapter8/Assets (develop)
$ git checkout 36b7392 GitRevisited.cs
```

你可以使用以下 git diff 命令查看该版本与另一个版本之间的区别：

```
alex@kita:Buggy MINGW64 ~/Documents/BookContents/Chapters/Chapter8/Assets (develop)
$ git diff 500fcd1 GitRevisited.cs
diff --git a/Assets/Chapter8/Assets/GitRevisited.cs b/Assets/Chapter8/Assets/GitRevisited.cs
index 1946902..c3e366 100644
--- a/Assets/Chapter8/Assets/GitRevisited.cs
+++ b/Assets/Chapter8/Assets/GitRevisited.cs
@@ -9,7 +9,8 @@ namespace Chapter8.4
 // Start is called before the first frame update
 void Start()
 {
 -   Debug.Log("Player One Start");
 +   Debug.Log("Player 1 Start");
 +   Debug.Log("Slashed Line");
 }

 // Update is called once per frame
```

在你的控制台中，+ 表示添加的行，- 表示删除的行。更改上下方的行是可见的，以帮助识别更改所在的上下文。你也可以随时使用 git diff 来查看当前的更改。

这里的场景很基础，但命令是相同的。仍有许多 git 命令未被揭示，但要做到这一点需要一整本新书。Git 足够流行，大多数问题都可以通过快速的互联网搜索找到几个答案。

## 8.5 递归

> “要理解递归，你必须先理解递归。”
> ——James Teal

我们已经学习了大多数基本的迭代循环。for、while、do while、foreach，甚至 goto 都可以用于遍历任务。在这些选项中，我们只能将它们添加到函数体中。

### for 循环：

```
//for loop
for (int i = 0; i < 10; i++)
{
    Debug.Log("for:" + i);
}
```

### while 循环：

```
// while loop
int i = 0;
while (i < 10)
{
    Debug.Log("while:" + i);
    i++;
}
```

### do 循环：

```
// do loop
int i = 0;
do
{
    Debug.Log("do:" + i);
    i++;
} while (i < 10);
```

### foreach：

```
// foreach loop
int[] ints = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
foreach (int i in ints)
{
    Debug.Log("foreach:" + i);
}
```

### 枚举器：

```
// enumerator
int[] ints = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
IEnumerator enumerator = ints.GetEnumerator();
while (enumerator.MoveNext())
{
    Debug.Log("enumerator:" + enumerator.Current);
}
```

### 不太可能的 goto：

```
{ // goto
int i = 0;
BEGIN:
if (i < 10)
{
    Debug.Log("goto:" + i);
    i++;
    goto BEGIN;
}
}
```

这些循环中的每一个都会从 0 计数到 9，并且它们都在 `UseLoops()` 函数内运行。但是，如果我们想要创建一个自包含的函数，可能需要考虑递归函数。递归函数或方法是指任何会调用自身的方法。
递归常用于处理复杂的数据集。如果我们不确定一组参数中埋藏了多少层数据，就需要一个灵活的系统来处理给定的内容。

### 8.5.1 基本示例

在 Recursion_Scene 中，附加到同名游戏对象上的 Recursion 脚本包含以下内容：

```
// begin function
recurse(0); // <- start recurse
void recurse(int i)
{
    if (i < 10) // <- check i
    {
        Debug.Log("recurse:" + i);
        i++; // <- iterate i
        recurse(i); // ->
    }
}
```

### 8.5.2 理解递归

最初使用递归函数可能会有点绕。很容易让自己陷入永远不会结束的循环。理解递归为什么有效对于更有效地使用它非常重要。递归函数的第一条规则是有一个明确的条件，使函数在不调用自身的情况下返回。这就是函数跳出自身的方式。如果我们看上面的示例，if 语句有一个明确的逃逸条件，recurse 函数不会在其中调用自身。

```
int i = 11;

if (i > 10)
{
    Debug.Log(i);
    i++;
    // code isn't
    // reached.
}
```

此语句不会再次调用 recurse() 函数，因此递归在此停止。递归重复自身的原因是函数在某个时刻会调用自身。一旦函数停止调用自身，递归就终止了。要通过另一个示例观察这一点，请考虑以下内容：

CountDownRecursion(10);

```
void CountDownRecursion(int i)
{
    Debug.Log(i);
    if (i > 0)
    {
        i--;
        // Only called when
        // the if statement
        // is true.
        CountDownRecursion(i);
    }
}
```

这里可以看到，int i 在递归前刚好被减一。一旦 i 不再大于 0，函数就不会再调用自身。一旦函数停止调用自身，函数就结束了，我们到达了递归循环的末尾。

### 8.5.3 实践中

处理带有许多子对象的数据集时，我们可能需要在 for 循环中嵌套 for 循环才能遍历所有数据。如果下面还有另一层数据，我们甚至可能在不知不觉中错过它。为了开始，构建一个简单的游戏对象组将是我们的第一个目标。这样我们就有东西可以排序了。

```
GameObject top = new GameObject("6_0");
CreateHierarchy(top, 5);
void CreateHierarchy(GameObject parent, int a)
{
    GameObject[] subObjs = new GameObject[a];
    int b = 0;
    while (b < a)
    {
        subObjs[b] = new GameObject(a + "_" + b);
        subObjs[b].transform.SetParent(parent.transform);
        b++;
    }

    // decrease the iterations
    a--;
    foreach (GameObject sub in subObjs)
    {
        CreateHierarchy(sub, a);
    }
}
```

上述代码将在场景中生成游戏对象层次结构。一些游戏对象保持折叠状态。上述代码是一个递归函数，用于在父对象下创建若干个对象。每次迭代比上一次少一次。在场景中，它们以这种方式被设置了父子关系，从而创建出你在以下层次结构中看到的嵌套游戏对象：

![](img/c2d973d966e3bd0374c67db0671bafd0_613_0.png)

现在我们想要创建一个递归函数，它调用自身以通过单次调用遍历所有游戏对象。添加递归函数后，我们只需要在对象层次结构创建后调用它即可。

```
LogObjects(top.transform);
void LogObjects(Transform a)
{
    Debug.Log(a.gameObject.name);
    foreach (Transform b in a)
    {
        LogObjects(b);
    }
}
```

在场景中拥有复杂层次结构时，我们希望通过将游戏对象传递给递归函数 LogObjects()，在控制面板中打印每个游戏对象的名称。这看起来很简单，但在这个简单的函数 LogObjects() 在控制面板中的行为非常有趣。

![](img/c2d973d966e3bd0374c67db0671bafd0_614_0.png)

如果你查看日志，会注意到单个条目被列出了多次！日志的第一部分 Recursion: 指示调用源自的类。它告诉我们哪个文件正在发送控制台输出命令。

之后我们会得到正在进行调用的函数名 UseHierarchy，它指示哪个函数创建了在控制面板中高亮显示的 Debug.Log。

该函数已被调用多次！这证明递归正在正确地调用自身。在控制面板中看到这种行为也非常有趣。与其仅仅打印层次结构中每个游戏对象的名称，不如利用我们正在遍历的信息来制作更有用的东西。

