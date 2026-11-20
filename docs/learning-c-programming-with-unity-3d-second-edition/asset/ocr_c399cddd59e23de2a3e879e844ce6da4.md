Now the rest of the Update() function can be filled in.

```
// get the position of the "barrel" of the weapon
Vector3 pos = ProjectileStart.transform.position;
// get the rotation of the "barrel" of the weapon
Quaternion rot = ProjectileStart.transform.rotation;
// create a new projectile with the barrel position
// and rotation.
Instantiate(ProjectileObject, pos, rot);
// make a pewl noise
GetComponent<AudioSource>().PlayOneShot(BlasterShotClip);
```

We get a Vector3 and a Quaternion from the ProjectileStart object and assign it to the Instantiate function that uses the "Original" as a template to create a new projectile. Once the object is created we play a "Pew!" sound. So what is the projectile?

# 4.10.2 The Projectile

The projectile has three features. First, it has a travel speed; second, it's got a life time; and last, it's got a damage value. To ensure that the world doesn't get populated with too many bullets that never hit anything we assign a number to terminate a projectile after a time limit.

![](bbox=[0.215, 0.49, 0.79, 0.58])

In the Start() function we use the Life Time's value to both Get and Set a time limit.

```
LifeTime = Time.time + LifeTime;
```

Here, imagine that if time was 3, it's just assigned 3 + the Current Time which might be 21 seconds into the game. With that math, Life Time of 3 becomes Current Time 21 + Life Time 3. This sets the end of life to 24. So in Update we check the following:

```
if (Time.time >= LifeTime)
{
    Destroy(this.gameObject);
}
```

When the current time is past the Life Time of the Projectile GameObject, the projectile destroys itself. The speed value is used to set its initial Velocity when it's created.

```
GetComponent<Rigidbody>().velocity = transform.forward * Speed;
```