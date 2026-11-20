

```csharp
public class UpdateReflection
{
    GameObject Mirror;
    Vector3 Reflection;

    public UpdateReflection(GameObject original, GameObject mirror, Vector3 reflection)
    {
        UpdatesReflected reflector = original.AddComponent<UpdatesReflected>();
        reflector.ReflectionUpdateEvent += OnReflectionUpdated;
        Mirror = mirror;
        Reflection = reflection;
    }

    public void OnReflectionUpdated(Transform t)
    {
        // update the mirrored position
        Vector3 reflectedPosition = new Vector3()
        {
            x = t.position.x * Reflection.x,
            y = t.position.y * Reflection.y,
            z = t.position.z * Reflection.z
        };
        Mirror.transform.position = reflectedPosition;

        // now update the mirrored rotation
        Vector3 reflectedRotation = new Vector3()
        {
            x = t.localEulerAngles.x * -Reflection.x,
            y = t.localEulerAngles.y * -Reflection.y,
            z = t.localEulerAngles.z * -Reflection.z
        };
        Mirror.transform.localEulerAngles = reflectedRotation;
    }
}
```

UpdateReflection 类跟踪两个事物：镜像对象和反射向量。创建时，它会向原始对象添加名为 UpdatesReflected 的组件。UpdatesReflected 对象具有一个更新事件，用于调用 OnReflectionUpdated 函数。更新会根据反射轴值设置镜像对象的位置和旋转。

```csharp
public class UpdatesReflected : MonoBehaviour
{
    public delegate void UpdateReflected(Transform transform);
    public event UpdateReflected ReflectionUpdateEvent;
    private void Update()
    {
        ReflectionUpdateEvent?.Invoke(transform);
    }
}
```

原始对象附加了 MonoBehaviour UpdatesReflected，其中 ReflectionUpdateEvent 调用 UpdateReflection 类中的 OnReflectionUpdated 函数。事件会传递原始对象的 transform，以便镜像对象知道原始对象的 transform 已更新到什么状态。

![](img/c2d973d966e3bd0374c67db0671bafd0_564_0.png)

由于更新事件通过 UpdateReflection 类发送到 Mirror 对象，我们得到了一个镜像原始对象位置和旋转的对象。

简化的 gameObject.Mirror() 函数调用在幕后执行了大量步骤，以创建看似简单的任务。这意味着，看似简单的任务可能隐藏着大量的复杂性。

## 7.16.5 我们学到了什么

在 Unity 3D 的小型 C# 类中经常出现的其他有趣技巧是限制库的使用量。当你添加 using System; 之类的指令时，你会包含大量需要访问的内存。运行游戏时不一定会使用这些内存；但是，编译代码时会使用。

为了方便使用，可以简单地使用如下示例：

```csharp
using Vec3 = UnityEngine.Vector3;
```

这将 Vector3 缩短为 Vec3。这样做有助于减少命名空间冲突，并加快在 MonoDevelop 的自动完成功能中选择名称的速度。正常行为始终在弹出列表中将 Vector3 放在 Vector3 上方。一段时间后，如果你习惯使用 Vec3，则可以轻松替换此行为。

通常的做法是使用常规名称，以防需要库的其余部分。但是，了解这种技巧是可能的，以防你遇到奇怪的情况。在 Unity 3D 中工作，对于 .NET Framework 提供的完整功能集，哪些代码可用、哪些不可用，存在特定的限制。

Unity 3D 的开发人员致力于支持多种不同的平台，最低公共分母设定了标准的高度。了解一门专注的语言很棒；这就是 Unity 3D 成为学习 C# 的绝佳平台的原因。一旦你了解了语言的工作原理，最好去探索其他开发环境，在那里你可以使用完整的 .NET Framework 来制作游戏。永远不要限制自己。

## 7.17 析构函数

当你忙着创建对象时，Unity 3D 正忙着清理它们。如果你快速清理它们，就可以限制 Unity 3D 执行此操作的频率和所需时间。我们在第 5 章和第 6 章中查看了构造函数。析构函数与构造函数相反。C# 是一种垃圾回收语言，因此在大多数情况下，当你的对象不再被引用时，你不需要对自己的数据进行特定的清理。但是，当你开始使用非安全代码时，可能需要更多的清理。

Unity 3D 在任何基于 MonoBehaviour 的对象被销毁后提供 OnDestroy() 事件。如果你想销毁一个不基于 MonoBehaviour 的对象，则没有 OnDestroy() 事件。因此，还有什么可做的呢？

### 7.17.1 基本示例

在 Destructors 项目中，打开附加到 Main Camera 的 Example.cs 组件，同时打开 DestroyMe.cs 文件。DestroyMe 同时具有构造函数和析构函数。

```csharp
public class SelfDestructor : Object
{
    string Name;

    // Constructor
    public SelfDestructor(string name)
    {
        Name = name;
        Debug.Log(Name + " says hello.");
    }

    // Destructor
    ~SelfDestructor()
    {
        Debug.Log(Name + " says goodbye.");
    }
}
```

析构函数可以通过类标识符前的 ~（波浪号）来识别。析构函数有点像一个外观非常简单的构造函数，在对象被垃圾回收时随时被调用。C# 是一个垃圾回收环境。特定的析构函数并没有专门写入语言中。如果几秒钟过去了，类中没有任何活动，也没有任何内容访问该类，则未使用的类会自动销毁。

```csharp
void UseSelfDestructor()
{
    SelfDestructor bomb = new SelfDestructor("Bob-omb");
    // Bob-omb says hello.

    // after ~5 seconds
    // Bob-omb says goodbye.
}
```

在 Destructors_Scene 中附加到 Destructors 游戏对象的 Destructors.cs 中，我们创建 SelfDestructor() 类的一个实例。创建新的 SelfDestructor 时，我们会给它一个名称，以便知道清理了什么以及何时清理。如果运行游戏场景，游戏开始时会在控制台中看到 "Bob-omb says hello."。

几秒钟后，我们看到 "Bob-omb says goodbye."。销毁对象还有其他方法。

```csharp
private UnityEngine.Object Bomber;
void UseDestroyBomber()
{
    Bomber = new SelfDestructor("Bomber");
    do
    {
        Bomber = null;
        GC.Collect(GC.MaxGeneration, GCCollectionMode.Forced, true);
    } while (Bomber != null);
}
```

在此代码函数中，我们分配并销毁 SelfDestructor Bomber。日志会立即显示 hello 和 goodbye。

![](img/c2d973d966e3bd0374c67db0671bafd0_566_0.png)

Bomber 继承自 Object，因此我们可以将变量存储为 UnityEngine.Object 类型的 Bomber。创建类级变量的一个奇怪副作用是，它们有时会在编辑器运行时创建。当 Bomber 变量更改为 SelfDestructor 类型时，可以观察到这一点。

![](img/c2d973d966e3bd0374c67db0671bafd0_566_1.png)

第一行会出现神秘的 "says goodbye."，并在 "Bomber says hello." 行之后再次出现。Unity 的一般做法是让 Unity（或者更准确地说是 .NET）在后台自行运行垃圾回收（GC）周期，不要干预。

一般来说，C# 中的 GC 是自动工作的。对于结构体之类的对象，GC 应该会非常快完成。只有在需要处理许多类对象时，才需要密切关注正在创建的对象数量。

自动 GC 在随机间隔执行。通常，GC 对 PC 影响不大。内存和 CPU 运行速度非常快，以至于 GC 发生时无法察觉。

在移动设备上，GC 可能会导致每隔几秒钟帧率突然下降。GC 周期之间的间隔可能取决于对象创建的频率而更长或更短。因此，构建某种方案来自行跟踪和销毁对象非常重要。强制垃圾回收通常不被推荐。在上面的日志中，这是否意味着内存中有三个 SelfDestructor 对象？很难确切说，但看起来确实如此。由于编辑器中这些奇怪的行为，很难确切地说明强制垃圾回收时事物会如何反应。

出于不可预测性的原因，最好创建一个对象池，这样可以避免在场景中创建和销毁几十个甚至数百个对象的问题。

