Now we have a system to toggle between each state after 3.0f seconds or so. The return; after the label tells the Update() function to stop evaluating code at the return and start over from the top. To add to the ideling behavior, we'll create a new function called LookAround().

```
void LookAround()
{
    GameObject[] Zombies = (GameObject[])
    GameObject.FindObjectsOfType(typeof(GameObject));
    foreach (GameObject go in Zombies)
    {
        ZombieState z = go.GetComponent<ZombieState>();
        if(z == null || z == this)
        {
            continue;
        }
        Vector3 v = go.transform.position - transform.position;
        float distanceToGo = v.magnitude;
        if (distanceToGo < closestDistance)
        {
            closestDistance = distanceToGo;
            closestGameObject = go;
        }
        if (distanceToGo > furthestDistance)
        {
            furthestDistance = distanceToGo;
            furthestGameObject = go;
        }
    }
}
```

This function has a few things going on here. First, we have the line at the top:

```
GameObject[] Zombies = (GameObject[])
GameObject.FindObjectsOfType(typeof(GameObject));
```

This looks through all of the GameObjects in the scene and prepares an array populated with every game object in the scene called Zombies. Now that we have an array, we can iterate through each one looking for another zombie. To do this, we start with a foreach loop.

```
foreach (GameObject go in Zombies)
{
    ZombieState z = go.GetComponent<ZombieState>();
}
```

Then we use ZombieState z = go.GetComponent<ZombieState>(); to check if the GameObject go has a ZombieState component attached to it. This ensures that we don't iterate through things such as the ground plane, light, or main camera. To make this check, we use the following lines:

```
if (z == null || z == this)
{
    continue;
}
```

# 6.16.3 This as a Reference to Yourself

Here we're also seeing z == this, which is important to point out. The array that is being returned includes all objects in the scene, with a ZombieState component attached. This includes the ZombieState that is doing the checking.