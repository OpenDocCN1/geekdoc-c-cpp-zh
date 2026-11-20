

如果调用了事件但没有接收者，则会出现 NullReferenceException。要解决这个问题，我们只需添加一个检查来确保事件不为 null，这应该始终如此。

```csharp
if (ProperEvent != null)
{
    ProperEvent(this, new EventArgs<float>(3.14f));
}
```

接下来，我们希望灯光准备一个函数来接收调用。在 EventListener 类中，我们将添加以下函数来接收传入的事件。

```csharp
public void ProximityEvent(object sender, EventArgs e)
{
    EventArgs<float> eVal = (EventArgs<float>)e;
    Debug.Log(eVal.Value);
}
```

这将获取 EventArg e 并将其转换为我们要查找的函数的正确泛型版本。EventArgs<float> eVal 是为泛型类型设置变量的正确形式。要将其转换为 EventArgs<float>，请使用 (EventArgs<float>)e 进行预期类型的转换。需要注意的是，在这种情况下使用了转换。类型变量结构是一个显式转换。不要让 EventArgs<T> 中括号内的额外 <> 让你困惑。一旦转换为 EventArgs<float>，该类中的公共 T Value 现在就可以访问了。

EventListener 应该将自身添加到 EventDispatcher 的 ProperEvent 中。当 EventDispatcher 中的 ProperEvent() 被调用时，EventListener 中的 ProximityEvent() 也会被调用。

```csharp
void Start ()
{
    EventDispatcher dispatcher =
    GameObject.Find("Main Camera").GetComponent<EventDispatcher>();
    dispatcher.ProperEvent += ProximityEvent;
}
```

因此，我们应该从 EventListener 发送出 3.14。我们仍然可以使用之前相同的 bool 来检查事件的有效性。现在，建立一个真正的系统来触发这些事件是个好主意。EventDispatcher 应该是 Update() 函数中唯一包含代码的类。

```csharp
private bool isClose;
void Update ()
{
    GameObject target =
    GameObject.Find("Point light");
    Vector3 targetVector =
    target.transform.position - transform.position;
    float distanceToTarget = targetVector.magnitude;
    if (distanceToTarget < 10 && isClose)
    {
        ProperEvent(this, new EventArgs<float>(distanceToTarget));
        isClose = true;
    }
    if (distanceToTarget > 10 && isClose)
    {
        ProperEvent(this, new EventArgs<float>(distanceToTarget));
        isClose = false;
    }
}
```

在这里，我们检查是否靠近灯光目标。我们使用同样的函数来检查与目标的距离。如果靠近目标，我们将 isClose 设置为 true；否则，将 isClose 设置为 false。这样，我们就可以防止事件在每次评估 Update() 时都触发。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_561_0.png)

现在，如果我们运行游戏并在场景中围绕灯光移动主摄像机，控制面板中会弹出一些数字。现在我们需要做的就是决定在 ProximityEvent 函数中如何处理传入的 EventArg。回到 EventListener，我们将 ProximityEvent 函数更改为以下内容：

```csharp
public void ProximityEvent(object sender, EventArgs e)
{
    EventArgs<float> eVal = (EventArgs<float>)e;
    if(eVal.Value > 10)
    {
        gameObject.GetComponent<Light>().intensity = 0.1f;
    }
    else
    {
        gameObject.GetComponent<Light>().intensity = 2.0f;
    }
    Debug.Log(eVal.Value);
}
```

这样，我们将得到之前在 EventListener 的 Update() 函数中发现的行为。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_562_0.png)

这里的关键区别在于，此评估并未发生在灯光的 Update() 循环中。然而，我们有一个可怕的问题。如果我们复制这个灯光，主摄像机的 EventDispatcher 会将相同的 EventArg 发送给所有 EventListeners。

要解决这个问题，我们需要想出几种不同的解决方案。首先，场景中会有多个灯光。这意味着 GameObject.Find 将无法返回场景中的所有内容。其次是我们防止事件多次触发的 bool。

isClose 现在是相对于灯光的属性，而不是主摄像机，因此我们将其移到灯光本身上的 EventListener 类中。接下来，我们希望遍历灯光数组，这意味着需要一种不同的系统来查找场景中的每个灯光。

FindByTag 是一个更好的系统，因此我们希望选择场景中的所有灯光并为它们分配一个新标签。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_563_0.png)

在 Inspector 面板中选择 Point light，选择 Tag 旁边的弹出菜单，并在列表底部选择 Add Tag ...。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_563_1.png)

在第一个 Element 中输入 Lights，并选择场景中的所有灯光。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_563_2.png)

然后将 Tag 设置为 lights。因此，我们清理后的完整 EventDispatcher 代码如下所示：

```csharp
using UnityEngine;
using System.Collections;
using System;

public delegate void ProperEventHandler(object sender, EventArgs e);
public class EventArgs<T> : EventArgs
{
    public EventArgs(T v)
    {
        Value = v;
    }
    public T Value;
}
public class EventDispatcher : MonoBehaviour {
    public event ProperEventHandler ProperEvent;
    //Use this for initialization
    void Start ()
    {
    }
    //Update is called once per frame
    void Update ()
    {
        GameObject[] Lights = GameObject.FindGameObjectsWithTag("Lights") as GameObject[];
        foreach(GameObject l in Lights)
        {
            Vector3 targetVector = l.transform.position - transform.position ;
            float distanceToTarget = targetVector.magnitude;
            EventListener el = l.GetComponent<EventListener>();
            if(distanceToTarget < 10 && el.isClose)
            {
                ProperEvent(gameObject.transform, new EventArgs<float>(distanceToTarget));
                el.isClose = true;
            }
            if(distanceToTarget > 10 && el.isClose)
            {
                ProperEvent(gameObject.transform, new EventArgs<float>(distanceToTarget));
                el.isClose = false;
            }
        }
    }
}
```

因此，我们需要在脚本中引用 EventListener 来确定是否靠近特定对象。然后我们将 gameObject.transform 作为发送者发送。

现在，清理后的 EventListener 代码如下所示：

```csharp
using UnityEngine;
using System.Collections;
using System;
public class EventListener : MonoBehaviour
{
    public bool isClose;
    //Use this for initialization
    void Start ()
    {
        EventDispatcher dispatcher =
            GameObject.Find ("Main Camera").GetComponent<EventDispatcher> ();
        dispatcher.ProperEvent += ProximityEvent;
    }
    public void ProximityEvent (object sender, EventArgs e)
    {
        Transform t = sender as Transform;
        Vector3 targetVector = t.position - transform.position ;
        float distanceToTarget = targetVector.magnitude;
        if (distanceToTarget > 10)
        {
            gameObject.GetComponent<Light> ().intensity = 0.1f;
        }
        else
        {
            gameObject.GetComponent<Light> ().intensity = 2.0f;
        }
        Debug.Log (distanceToTarget);
    }
}
```

在这种情况下，我们没有使用 `EventArgs<T>`。我们可以向 `EventArgs` 参数发送任何值，例如生命值、弹药或吃掉的大脑数量。任何 `gameObject` 上不存在的特定信息都可以添加到 `EventArgs` 中。

## 7.15.6 我们学到了什么

以直观的方式使用事件很重要。在任何不需要逐帧更新的情况下，都应该实现事件。得益于继承，我们可以制作以下脚本并将其附加到任何灯光上。

```csharp
using UnityEngine;
using System.Collections;
using System;

public class ColorChanger : EventListener {
    public Color CloseColor;
    public Color FarColor;

    public override void ProximityEvent (object sender, EventArgs e)
    {
        Transform t = sender as Transform;
        Vector3 targetVector = t.position - transform.position ;
        float distanceToTarget = targetVector.magnitude;
        if (distanceToTarget > 10)
        {
            gameObject.GetComponent<Light> ().color = CloseColor;
        }
        else
        {
            gameObject.GetComponent<Light> ().color = FarColor;
        }
        Debug.Log (distanceToTarget);
    }
}

