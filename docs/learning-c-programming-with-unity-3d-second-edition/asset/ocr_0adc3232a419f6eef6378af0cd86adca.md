# 4.13 ScopeAgain

Scope was explored for a bit in Section 4.8, but there is some explaining left to do. We know that some variables exist only for the scope they were declared in. Other variables end up being shown in the Unity 3D Properties editor. This point doesn't explain how one class can talk to another class through a variable, or even whether this was even possible.

# 4.13.1 Visibility or Accessibility

Normally, variables and class definitions are considered private. This is usually implied and if you don't tell C# otherwise, it will assume you mean every variable to be private information.

+   - private
+   - public
+   - protected
+   - internal

There are only four keywords used to change the accessibility of a variable. Each one has a specific use and reason for being. For now, we'll examine the first two keywords in more depth. The keywords private and public are the two most-simple-to-understand ways to change a variable's accessibility.

We've used public before when we wanted a bool to show up in the Inspector panel in Unity 3D.

```
public bool SomeBool;
private void Start()
{
    SomeBool = true;
}
```

We have a public bool SomeBool; declared at the beginning of this ScopeAgain script. Because private is assumed, we can hide this by simply removing the public keyword. At the same time, we can be very explicit about hiding this bool by adding the private keyword.

```
private bool hiddenBool;
bool alsoHidden;
```

To the editor, there's no real difference between hiddenBool and alsoHidden. The differences will come in later when we look at inheritance. It's important to know about the other keywords that can precede both class and variable statements.

# 4.13.1.1 A Basic Example

For a better observation of a variable's scope, we're going to want to start with a scope project different from before. This time, we'll start with the MoreScope project. In this project, we have a scene file where our Main Camera has the MoreScope component added. On a cube in the same scene, we have another script component added called OtherScope.

Here's where things get interesting. From the camera, we're able to see the OtherScope class. This is indicated by MonoDevelop allowing us to access the OtherScope class as we type.