

{
    get { return mColor; }
    set { mColor = value; }
}
#endregion
public override void Initialize (Mesh mesh, Material material)
{
    base.Initialize(mesh, material);
    this.MyColor = new Color(1,0,0,1);
    MyMeshRenderer.material.color = this.MyColor;
}
}

## 7.6.3 基类

当新类相互派生时，它们只需要越来越小的调整来获得附加功能。专业化仅在基类及其下方的任何类之上添加薄薄的额外代码层。当从已经具备一些重要函数的类派生时，有一些重要的更改需要注意。

```
public override void Initialize (Mesh mesh, Material material)
{
    base.Initialize(mesh, material);
    this.MyColor = new Color(1,0,0,1);
    MyMeshRenderer.material.color = this.MyColor;
}
```

在 override void Initialize() 函数中，第一行是 base.Initialize(mesh, material)。这里有一些重要的新技巧值得我们看看。当在函数中调用 base 关键字时，这表明我们正在告知 C#，我们希望执行该代码前一层中已经完成的操作。我们可以探索一下代码的样子，看看 base.Initialize 实际上在做什么。

```
public override void Initialize (Mesh mesh, Material material)
{
    //from ChildA
    this.MyMesh = mesh;
    this.MyMaterial = material;
    me = new GameObject().this.ToString();
    MyMeshFilter = me.AddComponent<MeshFilter>();
    MyMeshFilter.mesh = this.MyMesh;
    MyMeshRenderer = me.AddComponent<MeshRenderer>();
    MyMeshRenderer.material = this.MyMaterial;
    //added to ChildA
    this.MyColor = new Color(1,0,0,1);
    MyMeshRenderer.material.color = this.MyColor;
}
```

base 关键字告诉 C# 在点运算符之后执行父类的函数版本。上面的代码就是该函数在 Unity 3D 中的样子。多亏了 base.Initialize，我们完成了等效的工作，而无需担心任何类型。如果不调用 base.Initialize()，我们就会失去网格材质和游戏对象创建及设置过程。

ChildB 基于 ChildA，而 ChildA 基于 BaseClass。这意味着 ChildB 和 ChildA 互相关联，因为它们都派生自 BaseClass。这意味着我们可以将它们都视为 BaseClass 对象。如果我们查看 ManageChildren.cs 类，将看到以下代码：

```
using UnityEngine;
using System.Collections;
public class ManageChildren : MonoBehaviour
{
    public Mesh ChildMesh;
    public Material ChildMaterial;
    BaseClass[] children;
    void Start ()
    {
        children = new BaseClass[2];
        children[0] = new ChildA();
        children[0].Initialize(ChildMesh, ChildMaterial);
        children[1] = new ChildB();
        children[1].Initialize(ChildMesh, ChildMaterial);
    }
    //Update is called once per frame
    void Update ()
    {
        for(int i = 0; i < children.Length; i++)
        {
            children[i].MoveForward(i*0.1f+0.1f, i*3.0f+1.5f);
            children[i].ChildUpdate();
            children[i].Speak();
        }
    }
}
```

该类派生自 MonoBehaviour，我们可以使用 Start() 和 Update() 函数。值得注意的是，这是我们在其中添加了代码的场景中唯一基于 MonoBehaviour 的活动类。在 ManageChildren 类中，我们有一个 BaseClass[] 数组和一个名为 children 的标识符。这意味着该数组可以接受任意数量的 BaseClass 类型对象。

在 Start() 函数中，我们实例化 ChildA() 和 ChildB()，并将它们都分配给 BaseClass[] 数组。这是有效的，因为它们都派生自 BaseClass。由于 BaseClass 具有抽象函数 MoveForward() 和 ChildUpdate()，因此可以在 Manager 的 Update() 函数中调用它们。这个 For 循环提供了一些动力，让这两个小家伙四处移动。

```
for(int i = 0; i < children.Length; i++)
{
    children[i].MoveForward(i*0.1f+0.1f, i*3.0f+1.5f);
    children[i].ChildUpdate();
    children[i].Speak();
}
```

这也为它们提供了一个说话的系统。这里重要的是，ChildA() 和 ChildB() 类是如何被锁定的。

```
children = new BaseClass[2];
children[0] = new ChildA();
children[0].
```

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_486_0.png)

```
Update is
id Update
for (int
{
```

在 Manager 内部，它们只有少数几个公开的函数或变量。除了 ChildUpdate()、Initialize()、MoveForward() 和 Speak() 之外，其余函数都派生自 object。这有几个不同的好处。首先，一旦代码开始工作，就很难被破坏。

代码通常会在内部变量从多个不同位置设置时崩溃。由于选项现在受到限制，你的代码必须对类的内部进行更改，因此我们的代码不太可能崩溃。如果我们没有为这两个子对象提供 BaseClass，那么我们将不得不像下面这样编写代码：

```
//Update is called once per frame
void Update ()
{
    if(firstChild != null)
    {
        firstChild.MoveForward(0.1f, 3.0f);
        firstChild.ChildUpdate ();
        firstChild.Speak();
    }
    if(secondChild != null)
    {
        secondChild.MoveForward(0.05f, -3.0f);
        secondChild.ChildUpdate ();
        secondChild.Speak();
    }
}
```

每个对象都需要单独初始化和更新。这完全违背了基类的初衷。我们仍然有一些巧妙但危险的技巧，可以在不需要扩大 ChildA 类规模的情况下为其添加功能。

## 7.6.4 分部类

如果我们在 ChildB 中，并决定 ChildA 确实缺少某种缩放函数，我们可以在不返回 ChildA 类并在那里添加代码的情况下添加它。虽然这种做法不合常规，可能偏离严格的编程实践，但仍然是可能的。

```
using UnityEngine;
using System.Collections;

//sneaking in some code to ChildA
public partial class ChildA : BaseClass {
    private float mScale;
    protected float MyScale
    {
        get {return mScale;}
        set {mScale = value;}
    }
}

public class ChildB : ChildA {
    #region ChildB_properties
    #region ChildB_functions
}
```

在 ChildA 类中，我们可以进入并更改 public class ChildA : BaseClass，并添加 partial 关键字，从而得到 public partial class ChildA : BaseClass。这使我们能够为 ChildA 类添加最后时刻的功能。

```
using UnityEngine;
using System.Collections;
public partial class ChildA : BaseClass {
    private float mScale;
    protected float MyScale {
        get {return mScale;}
        set {mScale = value;}
    }
    protected void SetScale(float scale)
    {
        MyScale = scale;
        me.transform.localScale = Vector3.one * MyScale;
    }
}
```

```
public class ChildB : ChildA {
    #region ChildB_properties
    #region ChildB_Fields
    public override void Initialize (Mesh mesh, Material material)
    {
        base.Initialize(mesh, material);
        this.MyColor = new Color(1,0,0,1);
        MyMeshRenderer.material.color = this.MyColor;
        //using the SetScale function just added to ChildA
        SetScale(2.0f);
    }
    } #endregion
}
```

因此，假设我们需要一个系统让 ChildB 将其缩放设置为某个任意的新大小，我们可以通过在 ChildB 中本地添加代码来实现，也可以确保任何其他从 ChildA 派生的类也具有此能力。这也意味着 ChildA 具有该新功能。

以这种方式使用分部类往往会将代码散落到处。这很快就会导致调试代码的愤怒之夜。虽然在某些情况下这可能非常有帮助，但最好心中牢记 partial 的最佳用例。

```
using UnityEngine;
using System.Collections;
public abstract partial class BaseClass {
    public enum Shapes {
        Box,
        Sphere
    }
    private Shapes mShape;
    protected Shapes MyShape
    {
        get{return mShape;}
        set{mShape = value;}
    }
    public abstract void SetShape(Shapes shape);
}
public partial class ChildA : BaseClass {
    public override void SetShape(Shapes shape)
    {
        switch (shape)
        case Shapes.Box:
```
