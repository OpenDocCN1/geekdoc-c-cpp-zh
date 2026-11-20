```
```
{
 obstacles [i] = new Obstacle();
 //fills in the array with new obstacles
 }
 }
 //Update is called once per frame
 void Update ()
 {
 }
}
```
```

Now we should allow the obstacle to generate an object for itself.

```
```
class Obstacle
{
 GameObject obstacle;
 //constructor
 public Obstacle()
 {
 obstacle = GameObject.CreatePrimitive(PrimitiveType.Cube);
 }
 }
```
```

In the nested class Obstacle, we add public Obstacle(), which is the constructor for the Obstacle class. Every new class has a default constructor. This might not be obvious, but it's true. If a specific constructor isn't provided, then when the constructor is called, nothing interesting happens. However, when we specify what to do when the class is instantiated, we get to do clever things such as creating primitives when the class is instantiated. The alternative would be something like the following:

```
```
class Obstacle {
 GameObject obstacle;
 //constructor
 public void InitObstacle() {
 obstacle = GameObject.CreatePrimitive(PrimitiveType.Cube);
 }
 }
 private Obstacle[] obstacles;
 private int ObstacleCount = 10;
 //Use this for initialization
 void Start () {
 obstacles = new Obstacle[ObstacleCount];
 //creates a new array of the size requested
 for (int i = 0; i < ObstacleCount; i++) {
 obstacles [i] = new Obstacle();
 obstacles[i].InitObstacle(); //extra function call
 }
 }
}
```
```

In the Start () when we fill in the Obstacle[] array, we would need to make an additional function call, which would then have to act like a constructor. If we need the obstacle to have a mesh any time it's instantiated, we may also add that functionality to the constructor. We have additional options as well. We can set up the correctly written constructor with a parameter.

```
```
public Obstacle(PrimitiveType primitive)
{
 obstacle = GameObject.CreatePrimitive(primitive);
}
```
```