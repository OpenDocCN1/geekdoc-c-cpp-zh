In the above example, we can use gameObject.transform.Reset(); to move the gameObject or any other object in the scene that has a transform to the origin as well as reset it’s rotation and scale. However, this does highlight the fact that Reset() should probably appear in a different class called TransformExtensions, or should it? Functions can be overloaded, so we can have more than one Reset() extension function in the class.

```
public static void Reset(this GameObject gameObject)
{
    gameObject.transform.position = Vector3.zero;
    gameObject.transform.rotation = Quaternion.identity;
    gameObject.transform.localScale = Vector3.one;
}
```

Here we have a Reset() function that works on both the GameObject and the Transform types. Perhaps we should rename GameObjectExtension to something more like GameExtensions. Naming classes and functions is such a big part of writing code. Going back into your code only to rename a class or function is called refactoring.

# 7.16.3 Overloading with Extensions

In addition to adding new functions to the Transform or gameObject through extensions, you’re also able to create new overloads to functions already in place. When the new Reset() extension is invoked, the gameObject moves to the origin of the scene. This includes if it’s parented to an object that’s moved away from the origin.

```
public static void SetParent(this Transform child, Transform parent, bool resetToWorldPosition = true)
{
    child.SetParent(parent);
    if (resetToWorldPosition)
    {
        child.Reset();
    }
}
```

The Transform object has a SetParent() function which has a few overloads in place. The first option sets the parent, but retains the child’s local position rotation and scale. The second set parent retains the world position after parenting. The function shown above sets the child to the origin of the scene after the parent is set.

```
GameObject go = new GameObject("child");
Debug.Log(go.transform.localPosition);
// (0.0, 0.0, 0.0)
go.transform.position = Vector3.one;
Debug.Log(go.transform.localPosition);
// (1.0, 1.0, 1.0)
GameObject parent = new GameObject("Parent");
parent.transform.position = new Vector3(0,0,1);
go.transform.SetParent(parent: transform, resetToWorldPosition: true);
Debug.Log(go.transform.localPosition);
// (0.0, 0.0, -1.0)
```