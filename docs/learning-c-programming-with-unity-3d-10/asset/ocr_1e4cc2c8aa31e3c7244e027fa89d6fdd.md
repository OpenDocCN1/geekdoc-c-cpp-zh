When the obstacles[] array is filled in, we can add a parameter to the class instantiating the call.

```
//Use this for initialization
void Start ()
{
    obstacles = new Obstacle[ObstacleCount];
    //creates a new array of the size requested
    for (int i = 0; i < ObstacleCount; i++)
    {
        obstacles [i] = new Obstacle(PrimitiveType.Sphere);
        //pick a different primitive
    }
}
```

This is clever and far more interesting. Therefore, now our TreadmillManager is creating an array of little spheres. We have a couple of decisions to make now that the cubes are being instantiated properly and the TreadmillManager has something to manage. These guys need to move, so should the TreadmillManager move them? Or perhaps they could each move on their own accord.

If the TreadmillManager were to keep each one's position, we'd need another array of positions to deal with, then tell each obstacle where it needs to be positioned, and then update each position. If some of the obstacles need to move in a pattern, it would mean additional behaviors and another array. This seems like a bad strategy.

```
class Obstacle
{
    GameObject obstacle;
    public enum MovementType
    {
        Static,
        Wave,
        Left,
        Right
    }
    MovementType movementType;
    //constructor
    public Obstacle(PrimitiveType primitive, MovementType movement)
    {
        obstacle = GameObject.CreatePrimitive(primitive);
        movementType = movement;
    }
}
```

Let's add in a variety of different MovementTypes. I'm using an enum, which limits us to only a few different possibilities. With enums, we can easily communicate to our designers what to expect when a MovementType is selected.

```
void Start ()
{
    obstacles = new Obstacle[ObstacleCount];
    //creates a new array of the size requested
    for (int i = 0; i < ObstacleCount; i++)
    {
        obstacles [i] = new Obstacle(PrimitiveType.Sphere,
        Obstacle.MovementType.Static);
    }
}
```

We'll pick a default MovementType for creating the new Obstacle () object. For now we'll just pick static, and then we'll add in a function to pick a different movement later on. Let's just add in a simple way to move the obstacle.