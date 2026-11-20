```
if (SKey) {
    pos.z -= 0.1f;
}
if (AKey) {
    pos.x -= 0.1f;
}
if (DKey) {
    pos.x += 0.1f;
}
gameObject.transform.position = pos;
}
}
```

At the class level, we need to create a new Vector3 variable to update each frame. Therefore, Vector3 pos; will store a new Vector3, using which we'll be able to update individual values. In the Start () function of the player class, we'll want to set the initial value of pos to where the object starts in the scene. The value for that is stored in transform.position; this goes the same for almost any GameObject that Unity 3D has in a scene.

With the start of any task, we're in need of collecting and holding onto data. Therefore, in the Zombie.cs class, we're going to add in a few new variables.

```
public static int numZombies;
public bool die;
public GameObject player;
public float speed = 0.01f;
```

We're going to use bool die to destroy a zombie when he gets too close to the player. Perhaps the zombies are self-destructive zombies; we'll just go with a simple method to decrement the numZombies value for now. Then, we're going to need to keep track of the player with a GameObject player variable. Making the bool die public, we'll be able to test this from the editor.

To fill in the data that we created, we're going to need to use the Start () function of zombie.

```
void Start ()
{
    player = GameObject.Find("Main Camera");
    numZombies++;
    Debug.Log(numZombies);
}
```

So we're adding player = GameObject.Find("Main Camera"); to use the GameObject's static function called Find(). It's not important at the moment to know how or why this function works. We're more interested in how to use the player object, or rather the Main Camera in the scene.

Once we've added those lines, it's time to add some work to the Update () function in the zombie class.

```
void Update ()
{
    Vector3 direction = (player.transform.position - transform.position).normalized;
    float distance = (player.transform.position - transform.position).magnitude;
}
```

We're going to want to get a couple of bits of more information that need to be updated in each frame. First is direction; we get the Vector3 direction by subtracting the player's position from the zombie's position. This value is then .normalized; to give us a value constrained to a value which doesn't exceed a value of 1 in any direction.