
```csharp
this.me = GameObject.CreatePrimitive(PrimitiveType.Cube);
break;
case Shapes.Sphere:
    this.me = GameObject.CreatePrimitive(PrimitiveType.Sphere);
    break;
}
}
```

Setting up both the base class and the immediate child at the same time reduces the number of places you might have to go in order to find any problem in the code. This still isn't the best use case; however, when implementing various interfaces, you can have a different class as a helper for each interface being implemented. This certainly helps separate the different tasks. Suppose, for instance, that the BaseClass looked something like the following:

```csharp
using UnityEngine;
using System.Collections;
public abstract partial class BaseClass : IEnumerator, ICollection {
    #region BaseProperties
    #endregion BaseMethods
}
```

Both the IEnumerator and the ICollection interfaces are rather complicated. Having BaseClassIEnumerator.cs and BaseClassICollection.cs would help. Each one would start the same as BaseClass, but the contents of each would be related to the interface they are implementing. Thanks to MonoDevelop, we have a quick way to generate the code we need.

```csharp
public abstract partial class BaseClass : IEnumerator, ICollection
{
}
```

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_489_0.png)

We can invoke the Show Code Generation window with the right click menu. This will open the following pop-up.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_490_0.png)

Down around the bottom are the required functions for building the IEnumerator interface. After the selections have been made, hit Enter on the keyboard and let MonoDevelop do some work for you. If you need a reminder of which functions are required for the IEnumerator interface, you can always just look at the error log in the Console panel.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_490_1.png)

This shows you what interface members are missing.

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

The resulting output into your code is enough to fulfill the IEnumerator, and the process can be repeated with the ICollection interface. Of course, the functions are all just throwing NotImplementedExceptions(); errors, but that's just until you get around to implementing the functions with your own code. MonoDevelop isn't going to do all of the work for you.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_491_0.png)

By adding the different partial classes to each one of these different files, the BaseClass is already getting to be quite big. However, the original file has not increased in complexity. Each partial addition has only added complexity to its own portion of the class. All of the new behaviors we've been adding are all being inherited by ChildA and ChildB. This is a remarkable amount of work that can be done with less effort, thanks to our simplifying how classes can be merged as needed.

Normally, Unity 3D would complain that the class name doesn't match the file name. This exception is made for classes not deriving from MonoBehaviour. By avoiding MonoBehaviour, we're more able to take some liberties with the C# language. The partial(), abstract(), and virtual() functions and classes offer a great deal of flexibility not allowed when deriving from MonoBehaviour.

### 7.6.5 Protected, Private, and Public

The accessibility keywords include protected to help shield your code from influence from other classes. This prevents bugs by other programmers from creeping into your code. You may have noticed in ChildB that the variables that were declared in both BaseClass and ChildA are all shown with a different icon in the pop-up.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_492_0.png)

In ChildB, we declared MyColor as public. This is indicated by the lock icon to the left of the auto-complete list.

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

The rest of the properties are visible, but they have a lock icon, which indicates that these values cannot be seen outside of this class. However, the protected variables aren't even in the list. Remember that there was an mColor mMaterial and a corresponding mProperty for each property in that pop-up list. A protected value means that the value should not be directly modified.

However, we get a different set of variables from another class. Going into the ManageChildren.cs class, we see only a few things. If we make a ChildB() and look at what properties we have available, we're very limited indeed.

```csharp
children[1] = new ChildB();
ChildB cb = new ChildB();
cb.My
```

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_493_0.png)

The only property available is MyColor, that's because it was left public. The rest are well hidden by the encapsulation provided by C#'s accessibility keywords.

## 7.6 What We've Learned

It's difficult to know when to make a split from one class to two. It's often only useful once you've gotten to a point where your update loops begin to have conditions if(enemyA)//do enemyA things, else//do enemyB things. Once this begins to show up more than once or twice, it's time to break out into a new class.

However, where does the break happen? Does enemyB break from enemyA or do you make a subclass for both of them, make both enemyA and enemyB based on a similar base Enemy and then branch A and B from the base? The logic is difficult to write to begin with, and often you'll end up going back over an old system and writing a new one from scratch.

This is often painful, but it's worth it. The second time, though, is almost always faster than the first time. Organizing everything into a clean simple group and branching with more reliable behaviors always comes once you've got a better understanding of what you wanted to do to begin with.

## 7.7 Optional Parameters

We've been putting a great deal of thought into how functions work and how we can make them more flexible through inheritance and overrides. The different features are not to add complications; they are meant to add flexibility. Once you get used to how the features work, you're allowed to do more things with less work. It's just a matter of understanding how the features work.

Hopefully, you're able to keep up with the break-neck speed at which we've been adding these features. If not, then it's time to practice what you know before going on. This is a pretty simple chapter that adds a pretty simple feature to our C# toolbox. Adding optional features is a pretty simple trick to our functions that often comes up. Normally, when we declare a function, we use syntax like the following:

```csharp
void MyFunction()
{
    //some code here...
}
```

Therefore, we've used a few different variations on how to manipulate the argument list of a function to get a few different uses out of a single function. We're allowed to use a few other tricks that can help make things a bit easier to deal with when making many changes. When the process of writing code gets to a fevered pitch, you're going to be needing to write a great deal of code fast and finding yourself going back to fix things quite a lot.

Say for a moment that you've written a function that appears in many different places but you want to change it. This would mean spending the time to fix it everywhere it's used, and this can be a boring time-consuming chore.

Therefore, you wrote a function that might look something like the following:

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

For a moment, let's pretend that the Start () function making use of CreateACube () is far too much work to change and we are incredibly lazy. What happens when we need to make some changes to the argument list but we don't want or feel like making many changes everywhere the function appears? For a moment, we want all of the current uses of the function to use the same code, which means that an override will not work.

Suppose there is a request to make a fundamental change to the CreateACube () function, which tells us that we need to make a third parameter set the scale of the cube. we have a few options that we've been introduced to. The first option is to make a second version of the CreateACube () function with a different signature that might look like the following:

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

This would mean that we have two different versions of the same function, only the second one has some additional statements, to take care of the third parameter. This should bring up the question. Isn't there a cleaner way to take care of any additional parameters without making more than one version of the same function? The answer is an optional parameter.
