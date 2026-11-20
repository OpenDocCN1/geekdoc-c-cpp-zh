```
//Update is called once per frame
void Update ()
{
    Obstacle.UpdatePosition(-0.1f);
    treadMillUpdates();
}
```

Once all of the object functions have been assigned to the delegate, you need to only use one line to update all of the objects. Obstacle.UpdatePosition() changes the zposition for all of the objects, and now treadMillUpdates() sets the position to the updated data.

```
using UnityEngine;
using System.Collections;
public class TreadmillManager : MonoBehaviour
{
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
        static float zposition;
        private float myZposition;
        //constructor
        public Obstacle(PrimitiveType primitive, MovementType movement)
        {
            obstacle = GameObject.CreatePrimitive(primitive);
            movementType = movement;
            myZposition = Random.Range(-10f, 10f);
            obstacle.transform.position =
            new Vector3(Random.Range(-10f, 10f),
            Random.Range(-10f, 10f),
            Random.Range(-10f, 10f));
        }
        //move the obstacle
        public static void UpdatePosition(float z)
        {
            zposition += z;
        }
        public void DrawObstacle()
        {
            Vector3 pos = obstacle.transform.position;
            pos.z = (zposition + myZposition) % 10f;
            obstacle.transform.position = pos;
        }
    }
    private Obstacle[] obstacles;
    public int ObstacleCount = 10;
    delegate void UpdateObstacles();
    UpdateObstacles treadMillUpdates;
    //Use this for initialization
    void Start ()
    {
        obstacles = new Obstacle[ObstacleCount];
    }
```