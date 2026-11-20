

```
float rx = Random.Range(-1000,1000);
float ry = Random.Range(-1000,1000);
float rz = Random.Range(-1000,1000);
g.transform.position = new Vector3(rx, ry, rz);
g.transform.localScale = new Vector3(10,10,10);
lotsOfObjects[i] = g;
}
}
```

Unity 3D 会在允许游戏开始之前，等待此函数完成而卡死数秒。绕过此问题的一种方法是使用协程。

```
IEnumerator FillUpObjects()
{
    lotsOfObjects = new GameObject[40000];
    for(int i = 0; i < 40000; i++)
    {
        GameObject g = GameObject.CreatePrimitive(PrimitiveType.Cube);
        g.name = i.ToString() + "_cube";
        float rx = Random.Range(-1000,1000);
        float ry = Random.Range(-1000,1000);
        float rz = Random.Range(-1000,1000);
        g.transform.position = new Vector3(rx, ry, rz);
        g.transform.localScale = new Vector3(10,10,10);
        lotsOfObjects[i] = g;
        yield return null;
    }
}
```

将函数的返回类型从 void 改为 IEnumerator，然后在 for 循环结束处添加 yield return null；以便 IEnumerator 接口有内容可返回。新的函数的调用方式与常规函数不同，如下面的代码所示：

```
void Start ()
{
    StartCoroutine("FillUpObjects");
}
```

StartCoroutine() 将 IEnumerator 作为协程调用。当游戏启动时，我们不会遇到卡死，但可以看到立方体在世界中填充。这是协程通常用法的一个简单示例。这是一个启动异常耗时函数的绝佳方法，无需等待其完成即可执行其余代码。

## 7.18.1.1 基本示例

不过，就游戏而言，协程有更有趣的用途。要了解其工作原理，我们将启动一个 Unity 3D 场景，并将名为 Concurrent 的新脚本挂载到主相机上。

```
using UnityEngine;
using System.Collections;
public class Concurrent : MonoBehaviour
{
    void Start ()
    {
        StartCoroutine (DelayStatement () );
    }
    IEnumerator DelayStatement ()
    {
        Debug.Log("Started at: " + Time.fixedTime);
        yield return new WaitForSeconds(3.0f);
        Debug.Log("Ended at: " + Time.fixedTime);
    }
}
```

通过上述代码，我们可以看到正在使用 StartCoroutine_Auto() 语句来调用函数。该函数使用 IEnumerator 接口定义，并标识为 DelayStatement。在 DelayStatement 代码块中，我们看到它以 Debug.Log("Started at: " + Time.fixedTime); 开头，后跟一个 yield 语句。

yield 语句 return new WaitForSeconds(i); 创建一个并发任务，并在 yield 处暂停 DelayStatement 代码块。一旦 yield 完成，它将释放函数的操作并允许其移动到下一条语句。同时，启动多个 Concurrent 协程也值得研究。

通过上述代码，我们得到以下输出。请注意，我们正在修改 Debug.Log() 以包含索引，以便在执行时识别每个 DelayStatement() 函数。

```
using UnityEngine;
using System.Collections;

public class Coroutines : MonoBehaviour {
    public bool startCoroutines;
    void Update () {
        if(startCoroutines)
        {
            for(int i = 0; i < 3; i++)
            {
                StartCoroutine_Auto(DelayStatement(i));
                startCoroutines = false;
            }
        }
    }

    IEnumerator DelayStatement(int i)
    {
        Debug.Log(i + " Started at: " + Time.fixedTime);
        yield return new WaitForSeconds(3.0f);
        Debug.Log(i + " Ended at: " + Time.fixedTime);
    }
}
```

```
0) Started at: 0.9
UnityEngine.Debug.Log(Object)
<DelayStatement>c__Iterator0:MoveNext() (at Assets/Concurrent.cs:23)
UnityEngine.MonoBehaviour:StartCoroutine_Auto(IEnumerator)
Concurrent:Update () (at Assets/Concurrent.cs:14)
1) Started at: 0.9
UnityEngine.Debug.Log(Object)
<DelayStatement>c__Iterator0:MoveNext() (at Assets/Concurrent.cs:23)
UnityEngine.MonoBehaviour:StartCoroutine_Auto(IEnumerator)
Concurrent:Update () (at Assets/Concurrent.cs:14)
2) Started at: 0.9
UnityEngine.Debug.Log(Object)
<DelayStatement>c__Iterator0:MoveNext() (at Assets/Concurrent.cs:23)
UnityEngine.MonoBehaviour:StartCoroutine_Auto(IEnumerator)
Concurrent:Update () (at Assets/Concurrent.cs:14)
0) Ended at: 3.92
UnityEngine.Debug.Log(Object)
<DelayStatement>c__Iterator0:MoveNext() (at Assets/Concurrent.cs:27)
1) Ended at: 3.92
UnityEngine.Debug.Log(Object)
<DelayStatement>c__Iterator0:MoveNext() (at Assets/Concurrent.cs:27)
2) Ended at: 3.92
UnityEngine.Debug.Log(Object)
<DelayStatement>c__Iterator0:MoveNext() (at Assets/Concurrent.cs:27)
```

三个并发任务 0、1 和 2 按顺序启动。在它们的 WaitForSeconds() 之后，它们按相同顺序完成。并发协程对许多任务都很有用。结合事件，并发任务可以为一组角色增加大量行为多样性。

## 7.18.2 设置计时器

在编程中，设置计时器是一项非常常见的任务。例如，我们可以使用以下代码每 3 秒执行一次特定任务。

```
public float NextTime;
public float WaitTime = 3;
void Update ()
{
    if(Time.fixedTime > NextTime )
    {
        Debug.Log("Do some timed task");
        NextTime = Time.fixedTime + WaitTime;
    }
}
```

Time.fixedTime 是游戏启动以来的秒数。一旦时间大于我们的 NextTime，我们就执行一个函数，或者在此情况下执行 Debug.Log()，然后将 NextTime 设置为 Time.fixedTime + WaitTime。在这种情况下，我们每 3 秒在控制台中打印一次 "Do some timed task"。

这样的计时器本身并不是大 CPU 占用者，但如果有成千上万个实例在运行 Time.fixedTime 和 NextTime 之间的比较，它们会迅速累积。这在移动设备上才会变得明显。使用协程，我们可以获得相同的行为，但无需在每一帧检查计时器。

使用以下代码，您可以拥有一个使用协程而非常规计时器的重复计时器：

```
public bool KeepRepeating = true;
public float RepeatTime = 2.0f;
void Start ()
{
    StartCoroutine(RepeatTimer(RepeatTime));
}
IEnumerator RepeatTimer (float t)
{
    while (KeepRepeating)
    {
        Debug.Log("Starting timer");
        yield return new WaitForSeconds(t);
        Debug.Log("Restarting Timer");
    }
}
```

这在 IEnumerator RepeatTimer() 中使用了一个 while 循环。WaitForSeconds() 使用传入参数 RepeatTime 为我们提供灵活性，以决定在 RepeatTimer() 重新启动前等待多久。当此 while 循环重新启动时，第一条语句 Debug.Log("Starting timer"); 会立即执行。

yield return new WaitForSeconds(); 语句之前的任何代码都将正常执行。这意味着您可以在 yield 之前设置新的 GameObject、添加组件并构建任意数量的系统。一旦 WaitForSeconds() 语句完成，所有后续行都将正常执行。因此，任何需要在计时器重置之前发生的事情都应该在这里发生。

要停止 RepeatTimer()，只需将 KeepRepeating 布尔值设置为 false，函数将不会重新启动。要重新启动协程，我们需要在 Update() 循环中放置一个 StartCoroutine。这将把我们的代码扩展为类似下面的内容：

```
public bool KeepRepeating = true;
public bool RestartCoroutine = false;
public float RepeatTime = 2.0f;
void Start ()
{
    StartCoroutine(RepeatTimer(RepeatTime));
}
IEnumerator RepeatTimer(float t)
{
    while (KeepRepeating)
    {
        Debug.Log("Starting timer");
        yield return new WaitForSeconds(t);
        Debug.Log("Restarting Timer");
    }
}
void Update ()
{
    if(RestartCoroutine)
    {
        KeepRepeating = true;
        StartCoroutine(RepeatTimer(RepeatTime));
        RestartCoroutine = false;
    }
}
```

从本质上讲，这仍然占用 Update() 函数的时间，因此最好使用事件来告诉协程开始。每一帧我们都需要检查 RestartCoroutine 是否为 true。同样，如果成百上千个对象都在进行此检查，我们就浪费了宝贵的 CPU 时间，实际上什么也不做。

使用 yield 关键字还有更多可以做的事情。从本质上讲，添加更多 yield 语句意味着我们可以让循环开始，做一件事，等待片刻，做第二件事，然后再次等待。

```
IEnumerator RepeatTimer(float t)
{
    while (KeepRepeating)
    {
        Debug.Log("do first thing");
        yield return new WaitForSeconds(t);
        Debug.Log("do second thing");
        yield return new WaitForSeconds(t);
        Debug.Log("do third thing");
        yield return new WaitForSeconds(t);
        Debug.Log("start over...");
    }
}
```

