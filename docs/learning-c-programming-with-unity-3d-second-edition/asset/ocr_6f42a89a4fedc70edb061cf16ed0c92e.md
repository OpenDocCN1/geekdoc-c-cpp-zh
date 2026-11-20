![](bbox=[0.29, 0.09, 0.7, 0.19])

As we begin to type Other, the class OtherScope appears in the Autocomplete pop-up. This tells us that there are accessible objects, which we can access from class to class. This is referred to as the global scope.

# ## 4.1.3.2 Global Scope

When each class is created in Unity 3D, C# is used to make additions to the global scope of the project. This means that throughout the project, each class will be able to see every other class. This also means we can't have two class files with the same name. If we manage to create two scripts with the same name, we'll get the following error.

> > Assets/OtherScopes/OtherScope.cs(4,14): error CS0101: The namespace 'global::' already contains a definition for 'OtherScope'

By creating two classes with the same name each class is added to the global namespace. This would happen should we define two variables with the same name in a class. Changing the name of one of the classes resolves the problem. There are other work arounds involving namespace, but we'll get to that later in Section 6.10.

Going back to the ScopeAgain script form the beginning of the tutorial we added an OtherScope other; variable. Next we want to assign a variable within other a value. In the game scene assign the OtherScope.cs class to a new Cube GameObject before running the game. In the MoreScope's Start() function, use the following statement.

```
```csharp
OtherScope other;
private void Start()
{
    SomeBool = true;
    other = (OtherScope)GameObject.FindObjectOfType(typeof(OtherScope));
    Debug.Log(other.gameObject.name);
}
```
```

Unity's GameObject class has a function called FindObjectOfType() that will search the scene for any object of the type we're requesting. The statement following the assignment to other is Debug.Log(other.gameObject.name), which prints the name of the gameObject that the component is attached to in the Console panel. When the game is run, we get the following output.

![](bbox=[0.3, 0.79, 0.7, 0.83])

This output indicates that we've correctly found and assigned the variable other to the component attached to the cube object in the scene. Now let's add some meaningful variables to OtherScope.

```
```csharp
public float Size;
Vector3 mScale;
```
```