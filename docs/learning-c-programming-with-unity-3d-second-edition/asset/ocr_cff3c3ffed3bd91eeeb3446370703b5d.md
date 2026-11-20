```
LogObjects(top.transform);
void LogObjects(Transform a)
{
    Debug.Log(a.gameObject.name);
    foreach (Transform b in a)
    {
        LogObjects(b);
    }
}
```

With a complex hierarchy in the scene, we want to see each one of the game object's names printed to the Console panel with the recursive function LogObjects() by passing it a game object. It looks pretty simple, but there's a very interesting behavior that's going on with this simple function LogObjects(); in the Console panel.

![](bbox=[0.163, 0.401, 0.838, 0.552])

If you look at the log, you'll notice a single listing is listed more than once! The first part of this log Recursion: indicates the class where the call is originating. It tells us what file is sending the Console output command.

After that we get the function name where a call is being made, UseHierarchy, which indicates what function has created the Debug.Log, highlighted in the Console panel.

The function has called several times! This is proof that the recursion is calling itself correctly. Also, it's quite interesting to see this behavior in action in the Console panel. Rather than just printing out the names of each game object in the hierarchy, we'd make something more useful with the information we're iterating through.