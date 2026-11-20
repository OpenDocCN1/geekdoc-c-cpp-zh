This statement prints the following output to the Console panel:

```
UnityEngine.Object[]
```

This statement means that objects is a UnityEngine.Object[] ( or an array of Unity 3D objects. This then means that objects becomes a UnityEngine.Object[] type once it's assigned. If we change Object to GameObject, var objects is now of type UnityEngine.GameObject[] when it's checked.

Now var objects has a type that can't be changed any more. The following code will throw an error:

```
void Start () {
    var objects = GameObject.FindObjectsOfType(typeof(GameObject));
    Debug.Log(objects);
    objects = 1;//assign var objects an int
}
```

As soon as we make this change, Unity 3D shows us the following error:

```
Assets/MyDynamic.cs(10,17): error CS0029: Cannot implicitly convert type 'int' to 'UnityEngine.Object[]'
```

Therefore, objects = 1; throws an error, telling us that int isn't a UnityEngine.Object[]; and it's right. Once a var gets assigned, that variable becomes the type it's been assigned to. However, we can do something more with dynamic.

```
void Start () {
    var objects = GameObject.FindObjectsOfType(typeof(GameObject));
    Debug.Log(objects);
    dynamic d = objects;
    d = 1;
}
```

The first thing we do is assign dynamic d to objects, making d a UnityEngine.Object[]. Then, we make a new assignment with d = 1, which changes the type form GameObject[] to int. The var would immediately raise an error; however, d isn't going to raise an error. dynamic variables can be changed any time they need to, even after an initial assignment.

If we're doing a lot of boxing and unboxing of various different types, we usually use var. The var and dynamic keywords are different, based on when the variable is turned into the type that's being used.

This means that you can assign d to a class and do something like d.DoSomething(); and call a function in the class assigned to the dynamic variable. Often, dynamic types aren't as useful, as they begin to break the strong type principles of C#. If every variable were dynamic, many problems could arise when the compiler tries to interpret your code. Not all operators work on all different data types. With dynamic data it becomes more difficult to catch data type mismatches before using them in an expression.

As yet, the dynamic type hasn't fully integrated into Unity 3D and breaks in many cases. Assigning anything to d after this case throws an error.

```
Internal compiler error. See the console log for more information. output was:error CS0518: The predefined type 'System.Runtime.CompilerServices.CallSite' is not defined or imported
error CS0518: The predefined type 'System.Runtime.CompilerServices.CallSite' is not defined or imported
```