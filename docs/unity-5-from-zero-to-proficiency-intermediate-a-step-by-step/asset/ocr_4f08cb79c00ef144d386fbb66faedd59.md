+   - Finally, we will modify the method Update as follows:

```
void Update()
{
    timer+=Time.deltaTime;
    if (timer >= explosionTime)
    {
        if (hasExploded == false)
        {
            Vector3 explosionPos = gameObject.transform.position;
            Collider [] colliders = Physics.OverlapSphere (explosionPos,
            radius);
            for (int i = 0; i < colliders.Length; i++)
            {
                if (colliders
                [i].gameObject.GetComponent<Rigidbody>() != null && colliders [i].gameObject.tag
                != "Player")
                {
                    GameObject objectTargeted = colliders
                    [i].gameObject;
                    if (objectTargeted.tag == "target")
                    objectTargeted.GetComponent<ManageNPC>().gotHitByGrenade();
                }
            }
            hasExploded = true;
            Destroy (gameObject);
        }
    }
}
```

In the previous code:

+   - We update the time.

+   - We also check whether the grenade should detonate (based on explosionTime).

+   - In this case, we look for all objects around the grenade with a Rigidbody component (i.e., these objects should be affected by the force exerted by the grenade); for this purpose we use the method Physics.OverlapSphere.

> > The method Physics.OverlapSphere checks for the presence of rigid bodies within a specific radius; in our case, once they have been found, the colliders of these objects are saved in the variable called colliders.

As you can see in the previous code, we are referring to a method called goHitByGrenade, from the script ManageNPC; however, this method does not exist yet, and you may have an error in the Console window for this reason.