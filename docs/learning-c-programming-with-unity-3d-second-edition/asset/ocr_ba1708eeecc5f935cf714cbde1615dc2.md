The first line in the override void Initialize() function is base.Initialize(mesh, material); Here we have some important new tricks to inspect. When the keyword base is invoked within a function, it's an indication that we're informing C# that we want to do what's already been done in the previous layer of that code. We can explore what the code looks like with what base.Initialize() is doing.

The base keyword tells C# to execute the parent classes' version of the function after the dot operator. The above code is what the function would look like to Unity 3D. Thanks to the base. Initialize(), we've done the equivalent of this work without having to worry about any types. Without invoking base. Initialize() we'd lose the mesh material and gameObject creation and setup process.

ChildB is based on ChildA and ChildB is based on BaseClass. This means that both ChildB and ChildA are related to one another because they both are also derived from BaseClass. This means that we can address them both as BaseClass objects. If we look at the ManageChildren.cs class, we'll have the following code:

```
public MeshFilter ChildMesh;
public Material ChildMaterial;
BaseClass[] children;

public void Initialize()
{
    children = new BaseClass[2];
    children[0] = new ChildA();
    children[0].Initialize(ChildMesh, ChildMaterial);
    children[1] = new ChildB();
    children[1].Initialize(ChildMesh, ChildMaterial);
}
//Update is called once per frame
private void Update()
{
    for (int i = 0; i < children.Length; i++)
    {
        children[i].MoveForward(i * 0.1f + 0.1f, i * 3.0f + 1.5f);
        children[i].UpdateChild();
        children[i].Speak();
    }
}
```

This class is derived from MonoBehavior and we have the benefit of the Start() and Update() functions to use. It's worth noting that this is the only class based on MonoBehavior active in the scene in which we've added any code to. In ManageChildren class, we have a BaseClass[] array and an identifier children. This means that the array can accept any number of BaseClass type objects.

In the Start() function, we instantiate ChildA() and ChildB() and assign both of them to the BaseClass[] array. This is valid since they both derive BaseClass. Because BaseClass had the abstract methods MoveForward() and ChildUpdate(), they can be called in the Update() function in the Manager. This for loop provides some motivation to make the two little guys move around.

This also provides a system for them to speak. What's important here is how both the ChildA() and ChildB() classes are locked down. Only the exposed functions are available to outside classes.