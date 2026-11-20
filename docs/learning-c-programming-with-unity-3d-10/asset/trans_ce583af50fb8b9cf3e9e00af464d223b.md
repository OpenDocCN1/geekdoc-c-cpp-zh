

```csharp
this.me = GameObject.CreatePrimitive(PrimitiveType.Cube);
break;
case Shapes.Sphere:
    this.me = GameObject.CreatePrimitive(PrimitiveType.Sphere);
    break;
}
}
```

同时设置基类和直接子类可以减少查找代码问题时可能需要查看的位置数量。这仍然不是最佳用例；不过，在实现各种接口时，可以为每个实现的接口使用不同的辅助类。这当然有助于分离不同的任务。例如，假设 BaseClass 大致如下所示：

```csharp
using UnityEngine;
using System.Collections;
public abstract partial class BaseClass : IEnumerator, ICollection {
    #region BaseProperties
    #endregion BaseMethods
}
```

IEnumerator 和 ICollection 接口都相当复杂。拥有 BaseClassIEnumerator.cs 和 BaseClassICollection.cs 会有所帮助。每个文件的开头都与 BaseClass 相同，但每个文件的内容都与其正在实现的接口相关。得益于 MonoDevelop，我们有一种快速生成所需代码的方法。

```csharp
public abstract partial class BaseClass : IEnumerator, ICollection
{
}
```

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_489_0.png)

可以通过右键菜单调用“显示代码生成”窗口。这将打开以下弹出窗口。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_490_0.png)

在底部附近是构建 IEnumerator 接口所需的函数。选择完成后，按键盘上的 Enter 键，让 MonoDevelop 为你完成一些工作。如果需要提醒哪些函数是 IEnumerator 接口所必需的，可以随时查看 Console 面板中的错误日志。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_490_1.png)

这会显示缺少哪些接口成员。

```csharp
using UnityEngine;
using System.Collections;
public abstract partial class BaseClass : IEnumerable, ICollection
{
    public IEnumerator GetEnumerator()
    {
        throw new System.NotImplementedException();
    }
    public bool MoveNext()
    {
        throw new System.NotImplementedException();
    }
    public void Reset()
    {
        throw new System.NotImplementedException();
    }
    public object Current
    {
        get
        {
            throw new System.NotImplementedException();
        }
    }
}
```

生成的代码输出足以满足 IEnumerator 的要求，并且该过程可以重复用于 ICollection 接口。当然，这些函数目前只是抛出 NotImplementedException() 错误，但这只是在你还没有用自己的代码实现这些函数之前的临时情况。MonoDevelop 不会为你完成所有工作。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_491_0.png)

通过将不同的 partial 类添加到每个不同的文件中，BaseClass 已经变得相当庞大。但是，原始文件的复杂度并没有增加。每个 partial 添加只为类的各自部分增加了复杂度。我们添加的所有新行为都被 ChildA 和 ChildB 继承。得益于我们简化了按需合并类的方式，这可以用更少的努力完成大量工作。

通常，Unity 3D 会抱怨类名与文件名不匹配。此例外适用于不继承自 MonoBehaviour 的类。通过避免使用 MonoBehaviour，我们能够更自由地使用 C# 语言。partial、abstract 和 virtual 函数及类提供了在继承自 MonoBehaviour 时不允许的大量灵活性。

### 7.6.5 受保护、私有和公共

可访问性关键字包括 protected，可帮助屏蔽其他类对代码的影响。这可以防止其他程序员的错误潜入你的代码。你可能已经注意到，在 ChildB 中，在 BaseClass 和 ChildA 中声明的变量在弹出窗口中都显示为不同的图标。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_492_0.png)

在 ChildB 中，我们将 MyColor 声明为 public。这由自动完成列表左侧的锁图标指示。

```csharp
public class ChildB : ChildA
{
    #region ChildB_properties
    private Color mColor;
    public Color MyColor
    {
        get {return mColor;}
        set {mColor = value;}
    }
    #endregion

    #region ChildB_functions
    public override void Initialize(Mesh mesh, Material material)
    {
        base.Initialize(mesh, material);
        this.MyColor = new Color(1, 0, 0, 1);
        MyMeshRenderer.material.color = this.MyColor;
        //using the SetScale function just added to ChildA
        SetScale(2.0f);
    }
    #endregion
}
```

其余属性可见，但带有锁图标，这表示这些值在类外部不可见。不过，protected 变量甚至不在列表中。请记住，弹出列表中的每个属性都有对应的 mColor、mMaterial 和 mProperty。protected 值意味着不应直接修改该值。

不过，从另一个类中我们得到的是一组不同的变量。进入 ManageChildren.cs 类，我们只能看到少数几项。如果创建一个 ChildB() 并查看可用属性，我们确实非常受限。

```csharp
children[1] = new ChildB();
ChildB cb = new ChildB();
cb.My
```

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_493_0.png)

唯一可用的属性是 MyColor，这是因为它被保留为 public。其余属性都被 C# 可访问性关键字提供的封装很好地隐藏起来了。

## 7.6 我们学到了什么

很难知道何时应该将一个类拆分为两个。通常只有在你的更新循环开始出现类似 if(enemyA)//执行敌人A的操作，else//执行敌人B的操作 的条件时才有用。当这种情况出现一两次以上时，就是拆分为新类的时候了。

不过，断点在哪里？enemyB 是从 enemyA 分离出来，还是为两者都创建子类，让 enemyA 和 enemyB 都基于类似的基类 Enemy，然后从基类分出 A 和 B？逻辑一开始就很难编写，而且你往往最终会回头重写旧系统，从头开始编写一个新系统。

这通常很痛苦，但值得这么做。不过，第二次几乎总是比第一次更快。只有在你对最初想要做什么有了更好的理解后，才会将一切组织成一个干净简单的群组，并通过更可靠的行为进行分支。

## 7.7 可选参数

我们一直在思考函数的工作原理，以及如何通过继承和重写使它们更加灵活。不同的功能不是为了增加复杂性，而是为了增加灵活性。一旦你习惯了这些功能的工作原理，就可以用更少的工作做更多的事情。这只是理解功能工作原理的问题。

希望你能跟上我们添加这些功能的飞快速度。如果不能，那么在继续之前，是时候练习你所知道的内容了。这是一个相当简单的章节，为我们的 C# 工具箱添加了一个相当简单的功能。为函数添加可选功能是一个常用的简单技巧。通常，当我们声明函数时，会使用类似以下的语法：

```csharp
void MyFunction()
{
    //some code here...
}
```

因此，我们使用了几种不同的方法来操作函数的参数列表，以便从单个函数中获得几种不同的用途。我们可以使用一些其他技巧，在进行许多更改时帮助事情变得更容易处理。当编写代码的进程进入白热化阶段，你将需要快速编写大量代码，并且经常发现自己需要回头修改问题。

假设你编写了一个在许多不同地方出现的函数，但你想更改它。这意味着要花时间在所有使用它的地方进行修复，这可能是一项枯燥且耗时的苦差事。

因此，你编写了一个可能如下所示的函数：

```csharp
public GameObject CreateACube(string cubeName, Vector3 position)
{
    GameObject cube = GameObject.CreatePrimitive(PrimitiveType.Cube);
    cube.name = cubeName;
    cube.transform.position = position;
    return cube;
}
//Use this for initialization
void Start ()
{
    GameObject c = CreateACube("bob", new Vector3(10,0,0));
    Debug.Log(c);
}
```

暂且假设使用 CreateACube() 的 Start() 函数修改起来工作量太大，而且我们非常懒惰。当我们需要更改参数列表，但又不想或不愿意在函数出现的每个地方都进行更改时会发生什么？暂时，我们希望函数的所有当前用途都使用相同的代码，这意味着重写不起作用。

假设有一个请求要求对 CreateACube() 函数进行根本性更改，这告诉我们需要添加第三个参数来设置立方体的缩放。我们有几个已介绍过的选项。第一个选项是创建一个具有不同签名的 CreateACube() 第二个版本，可能如下所示：

```csharp
public GameObject CreateACube(string cubeName, Vector3 position){
    GameObject cube = GameObject.CreatePrimitive(PrimitiveType.Cube);
    cube.name = cubeName;
    cube.transform.position = position;
    return cube;
}
public GameObject CreateACube(string cubeName, Vector3 position, float scale){
    GameObject cube = GameObject.CreatePrimitive(PrimitiveType.Cube);
    cube.name = cubeName;
    cube.transform.position = position;
    cube.transform.localScale = new Vector3(scale, scale, scale);
    return cube;
}
//Use this for initialization
void Start (){
    GameObject c = CreateACube("bob", new Vector3(10,0,0));
    //uses the first version of the function
    GameObject d = CreateACube("big_bob", new Vector3(0,10,0), 5.0f);
    //uses the second version of the same function
    Debug.Log(c);
    Debug.Log(d);
}
```

这意味着我们有两个相同函数的不同版本，只是第二个版本有一些额外的语句来处理第三个参数。这应该引发一个问题。有没有一种更干净的方法来处理任何额外参数，而无需制作同一函数的多个版本？答案是使用可选参数。

