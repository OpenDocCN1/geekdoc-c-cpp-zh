The above changes the coloring of the cubes to yet another pattern:

![](bbox=[0.255, 0.132, 0.745, 0.432])

Experimenting with different values in the “if” statements dramatically changes the colors of the cube array. Unreachable code can easily creep into nested if-else statements.

```
```csharp
if (2 < distance && distance < 4)
{
    mat.color = Color.red;
}
else
{
    mat.color = Color.white;
    if (cubePos.x > myPos.x)
    {
        mat.color = Color.blue;
        if (cubePos.z > myPos.z)
        {
            mat.color = Color.green;
        }
    }
    ~~else if (cubePos.x < myPos.x)~~
    {
        mat.color = Color.yellow;
    }
}
```
```

If you look closely, in the second “else” statement we have a condition if(cubePos.x > myPos.x) where we also ask inside of that else if(cubePos.x < myPos.x). The second statement will never be true. The second statement is excluded by the first. Unfortunately, this isn’t caught by Visual Studio, and isn’t flagged as unreachable code.