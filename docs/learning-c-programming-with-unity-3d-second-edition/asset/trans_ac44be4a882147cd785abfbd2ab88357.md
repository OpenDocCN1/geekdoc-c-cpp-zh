

将监听器与分发器断开连接是有效的，但脚本并未销毁自身。直到函数执行完毕后，才会调用 OnDestroy。

需要注意的是，垃圾回收是延迟的。对象在被销毁后通常仍会驻留在内存中几秒钟。因此，在实例化许多对象后，内存何时会被释放是不明确的。一旦释放，通常是一次性全部释放，并且常常会导致丢失一两帧。

## 7.17.5 我们学到了什么

当需要手动清理类时，会使用析构函数。当使用基于任何 Unity 3D 类对象的类时，不建议使用 OnDestroy() 函数来清除类创建的任何额外数据。建议任何不基于 Unity 3D 类的类使用析构函数，尽管创建不基于 Unity 3D 的类并不是常见做法。

当类向事件添加委托时，可以使用析构函数来移除委托。不幸的是，我们无法使用 -= 运算符来移除对事件监听器的引用。这仍会在内存中留下对已创建类的一些痕迹，并阻止 GC 清理该对象。

垃圾回收在固定间隔发生，通常每次遍历堆之间大约间隔一秒。堆是一块可能变得混乱的内存。当对象被移除时，它会留下一个空隙。在创建和销毁数百个对象后，堆可能变成一块由可用和不可用空间组成的“瑞士奶酪”。垃圾回收会尽可能频繁地缓解和清理堆。如果对堆进行更多处理，那么维护干净内存的性能开销将占据你的 CPU 周期。

性能与内存管理之间的平衡并不总是对你有利。随着改进的进行，可能会获得速度提升，但由你来尽可能精简内存使用，以便进行快速的 GC 遍历。

这是结构体优于类的原因之一。结构体被分配到游戏内存的不同区域，因此根本不需要垃圾回收。如果结构体作为类的一部分存储，则情况并非如此。结构体没有 ~Destroy() 函数，因此任何清理工作都需要在清除结构体之前完成。

```
struct SomeStruct
{
    public int MyInt;
    public SomeStruct(int myInt)
    {
        MyInt = myInt;
    }
}
```

```
void UseSomeStruct()
{
    SomeStruct[] LotsOfStructs = new SomeStruct[1000000];
    //allocates a bunch of memory.
    for(int i = 0; i < 1000000; i++)
    {
        LotsOfStructs[i] = new SomeStruct(i);
    }
    //as soon as we exit this function they're all gone.
}
```

归根结底，C# 允许以多种方式使用该语言；其优势远超内存管理的局限性。你创建游戏的任务不应被内存中挖洞并手动填补这些琐碎细节所阻碍。这种事情并不有趣，应该留给编写 C# 的人为你解决。

## 7.18 并发或协程

到目前为止，讨论的所有内容都是关于按顺序执行的代码编写。在代码执行过程中，每条语句都必须等待前一条语句完成其任务。大部分情况下，这都非常快速。

### 7.18.1 Yield

我们之前已经介绍过 IEnumerator 的用法；它是一个非常实用的接口，原因不止一个。IEnumerator 类型以遍历数组而闻名；此外，在 Unity 3D 中它还允许使用 yield。yield 关键字的主要目的是允许计算机继续执行函数，并允许类似于我们 Update() 循环的内容使用 yield 语句返回到该函数。

例如，如果有一个任务可能需要超过一个更新帧才能完成，我们可以使用带有 yield 的函数；这仅适用于 IEnumerator 函数。这意味着函数在被调用时开始，但随后允许我们再次返回并检查其进度。

例如，一个非常慢的函数，用随机放置的 40,000 个立方体填充场景，可能需要很长时间才能完成。

```
private bool UsedFillupObjects;
void FillupObjects()
{
    if (!UsedFillupObjects)
    {
        UsedFillupObjects = true;
        int numObjects = 50000;
        GameObject[] lotsOfObjects = new GameObject[numObjects];
        for (int i = 0; i < numObjects; i++)
        {
            GameObject g = GameObject.CreatePrimitive(PrimitiveType.Cube);
            g.name = i.ToString() + "_Cube";
            g.transform.position = new Vector3()
            {
                x = Random.Range(-1000, 1000),
                y = Random.Range(-1000, 1000),
                z = Random.Range(-1000, 1000),
            };
            g.transform.localScale = new Vector3()
            {
                x = Random.Range(1, 10),
                y = Random.Range(1, 10),
                z = Random.Range(1, 10)
            };
            lotsOfObjects[i] = g;
        }
        Debug.Log("Finished at: " + Time.fixedUnscaledTime);
    }
}
```

Unity 3D 会在游戏开始前等待此函数完成而卡死几秒钟。为了测量经过的时间，我们将在脚本的 Start 中记录日志，并在函数在第一个 Update() 循环中完成后再次记录日志。

```
private void Start()
{
    Debug.Log("Started at: " + Time.fixedUnscaledTime);
}

void Update()
{
    FillUpObjects();
}
```

取决于你的计算机速度，从脚本的 Start() 到 FillUpObjects 脚本结束的耗时会有所不同。

![](img/c2d973d966e3bd0374c67db0671bafd0_574_0.png)

解决此问题的一种方法是使用协程。在 System.Collections 库中有 IEnumerator。这是启用 foreach(thing in stuff) 枚举器类型的同类型类。

```
private bool UsedFillWithYield;
IEnumerator FillUpWithYield()
{
    if (!UsedFillWithYield)
    {
        UsedFillWithYield = true;
        int numObjects = 1000;
        GameObject[] lotsOfObjects = new GameObject[numObjects];
        for (int i = 0; i < numObjects; i++)
        {
            GameObject g = GameObject.CreatePrimitive(PrimitiveType.Cube);
            g.name = i.ToString() + " Cube";
            g.transform.position = new Vector3()
            {
                x = Random.Range(-1000, 1000),
                y = Random.Range(-1000, 1000),
                z = Random.Range(-1000, 1000)
            };
            g.transform.localScale = new Vector3()
            {
                x = Random.Range(1, 10),
                y = Random.Range(1, 10),
                z = Random.Range(1, 10)
            };
            lotsOfObjects[i] = g;
            /* Yield goes after an iteration */
            /* through the for loop. */
            yield return null;
        }
    }
    Debug.Log("Finished at: " + Time.fixedUnscaledTime);
}
```

与使用 void 不同，这里使用了 IEnumerator，然后在 for 循环结束处添加 yield return null；以便 IEnumerator 接口有内容可返回。这种新函数的调用方式与常规函数不同，如下面的调用所示：

```
StartCoroutine(FillUpWithYield());
```

StartCoroutine() 将 IEnumerator 作为协程调用。当游戏启动时，我们不会遇到卡死，但可以看到立方体在世界中填充。这是协程通常使用的一个简单示例。这是一种启动异常耗时函数的绝佳方法，无需等待其完成即可执行其余代码。使用此方法有一个缺点。仅生成 1000 个对象，创建立方体场所需的时间也要长得多。

![](img/c2d973d966e3bd0374c67db0671bafd0_575_0.png)

使用协程时，Update() 循环将继续运行。

```
int count;
void Update()
{
    /*
     * Section 7.18.1 Yield
     */
    //FillUpObjects();
    StartCoroutine(FillUpWithYield());
    Debug.Log(count++);
}
```

协程启动后，Debug.Log(count++); 会在 FillUpWithYield() 运行时继续打印数字。与不使用协程的相同函数形成对比。在不使用协程的情况下，你只需等待函数完成，然后才会调用 Debug.Log()。

### 7.18.1.1 基本示例

就游戏中可用的函数而言，协程有更多有趣的用途。为了了解其工作原理，我们将启动一个 Unity 3D 场景，并将一个名为 Concurrent 的新脚本附加到 Main Camera 上。

```
void UseDelayAStatement()
{
    StartCoroutine(DelayAStatement());    /*
     *                                      *
     * the function and parameter list      *
     * is added as a parameter to the       *
     * StartCoroutine function              *
     *                                      *
     */
}
```

```
IEnumerator DelayAStatement()
{
    Debug.Log("DelayAStatement Started at: " + Time.fixedTime);
    yield return new WaitForSeconds(3.0f);
    Debug.Log("DelayAStatement Finished at: " + Time.fixedTime);
}
```

