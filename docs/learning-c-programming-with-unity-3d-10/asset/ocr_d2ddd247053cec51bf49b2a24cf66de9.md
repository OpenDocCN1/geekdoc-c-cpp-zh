This means MonsterState.standing should be used to indicate the enum we are looking for. The mState stores the MonsterState's enum values that are being used.

To determine the state our monster should be in, we should collect some data in the scene. We'll need to do a bit of setup with a game scene to collect data from.

![](bbox=[0.125, 0.175, 0.875, 0.5])

I've added a cube and a sphere to the scene. Then I added the Player.cs component to the cube and the MonsterGenerator.cs to the sphere. To save some time, you will be able to grab the Unity 3D scene from my website for the book. It's still a good practice for you to do this work on your own.

My MonsterGenerator.cs code looks a bit like the following:

```
using UnityEngine;
using System.Collections;

public class MonsterGenerator : MonoBehaviour
{
    public int numMonsters;
    //Use this for initialization
    void Start ()
    {
        for (int i = 0; i < numMonsters; i++)
        {
            GameObject sphere =
                GameObject.CreatePrimitive(PrimitiveType.Sphere);
            sphere.AddComponent("Monster");
        }
    }
    //Update is called once per frame
    void Update ()
    {
    }
}
```

This code is similar to before where we created 10 objects and attached the Monster.cs component to a primitive. Running the game will produce 10 spheres, with Monster.cs attached to them.