# 6.11.4 Useful Parameters

Often, we need to test things out before using them. Let's say we want to create a new primitive cube in the scene, give it a useful name, and then set its position. This is a simple task, and our code might look like the following:

```
void Start ()
{
    GameObject g = GameObject.CreatePrimitive(PrimitiveType.Cube);
    g.name = "MrCube";
    g.transform.position = new Vector3(0,1,0);
}
```

Our cube is given a name, and it's assigned a place in the world. Next, let's say we want to make a bunch of different cubes in the same way. We could do something like the following:

```
void Start ()
{
    GameObject g = GameObject.CreatePrimitive(PrimitiveType.Cube);
    g.name = "MrCube";
    g.transform.position = new Vector3(0,1,0);
    GameObject h = GameObject.CreatePrimitive(PrimitiveType.Cube);
    h.name = "MrsCube";
    h.transform.position = new Vector3(0,2,0);
    GameObject i = GameObject.CreatePrimitive(PrimitiveType.Cube);
    i.name = "MissCube";
    i.transform.position = new Vector3(0,3,0);
    GameObject j = GameObject.CreatePrimitive(PrimitiveType.Cube);
    j.name = "CubeJr";
    j.transform.position = new Vector3(0,4,0);
}
```

If this code looks horrible, then you're learning. It's accomplishing a task properly, but in terms of programming, it's horrible. When you intend to do a simple task more than a few times, it's a good idea to turn it into a function. This is sometimes referred to as the “Rule of Three,” a term coined in an early programming book on refactoring code.

# 6.11.4.1 The Rule of Three

The Rule of Three is a simple idea that any time you need to do any given task more than three times it would be better served by creating a new simple procedure to accomplish the task that has been done manually. This reduces the chance of error in writing the same code more than three times. This also means that changing the procedure can be done in one place.

```
void CreateANamedObject (PrimitiveType pt, string n, Vector3 p)
{
    GameObject g = GameObject.CreatePrimitive(pt);
    g.name = n;
    g.transform.position = p;
}
```