Unity specific functions. Each partial class can live in a different .cs script. When working with a team, complex code merges can cause minor problems. One way to avoid this is splitting the work across multiple files.

```
public partial class ChildC : ChildA
{
}

public partial class ChildC : ChildA
{
}
```

In the ChildC class, we could go in and extend ChildA: BaseClass with the prefix partial before class so that we have public partial class ChildD: BaseClass. This gives us the ability to tack on last-minute functionality to the ChildA class.

```
// ChildCProperties.cs
public partial class ChildC : ChildA
{
    private float _scale;
    protected float Scale
    {
        get { return _scale; }
        set { _scale = value; }
    }
}
```

```
// ChildCFunctions.cs
public partial class ChildC : ChildA
{
    protected void SetScale(float scale)
    {
        Scale = scale;
        Me.transform.localScale = Vector3.one * Scale;
    }
    public override void Initialize(MeshFilter meshFilter, Material material)
    {
        base.Initialize(meshFilter, material);
        SetScale(2.0f);
    }
}
```

Therefore, say we needed a system for ChildB to set its scale to some arbitrary new size, we can do that by adding the code locally to ChildB, or we can make sure that anything else deriving from ChildA will also have this ability. This also means that ChildA has that new ability as well.

The result of using partial classes like this tends to scatter code all over the place. This quickly leads to angry nights debugging code. Although there are some cases in which this can be quite helpful, it’s best to start with the best use case for partial in mind.