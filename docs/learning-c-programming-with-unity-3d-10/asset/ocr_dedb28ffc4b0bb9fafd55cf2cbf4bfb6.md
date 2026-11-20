```
class Obstacle
{
    GameObject obstacle;
    public enum MovementType
    {
        Static,
        Wave,
        Left,
        Right,
    }
    MovementType movementType;
    //constructor
    public Obstacle(PrimitiveType primitive, MovementType movement)
    {
        obstacle = GameObject.CreatePrimitive(primitive);
        movementType = movement;
    }
    //Let's move the obstacle
    public void UpdatePosition(float z)
    {
        if (movementType == MovementType.Static)
        {
            Vector3 pos = new Vector3(0, 0, z);
            obstacle.transform.position += pos;
        }
    }
}
```

We're adding in a function at the end of the nested class called UpdatePosition() and then giving it a simple parameter for movement speed. In the declaration, we have public void UpdatePosition(float z);. We need to use the function in the parent class, so we have to make the declaration public. Next, we're not too concerned whether or not the function is doing its thing, so it'll return void.

```
//Update is called once per frame
void Update ()
{
    foreach(Obstacle o in obstacles)
    {
        o.UpdatePosition(-0.01f);
    }
}
```

In the parent class, we're adding a new foreach statement to the Update () function that is called each frame. This action moves all of the different spheres at the same rate down the z axis in the scene. This is an instruction sent to each object individually. Superficially this will work out, but there's a more simple method which we can use to give each obstacle the same function.

# 7.10.2.1 Add in a Private zposition Offset

In the Obstacle class, we need to give each obstacle its own zposition.

```
static float zposition;
private float myZposition;
//constructor
public Obstacle(PrimitiveType primitive, MovementType movement)
```