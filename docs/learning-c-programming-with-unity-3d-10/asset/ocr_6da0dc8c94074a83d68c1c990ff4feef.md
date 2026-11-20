Run away!!! The little sphere monsters will be chasing after the GameObject that has a Player.cs component attached. Before we go further, we should put some limits by using a bit of logic. If we get too close to the player, we should stop moving toward him. If we don't stop, then we'll eventually sit inside of the player. To do this, we'll need to know how far away from the player we are.

```
Void Update () {
    Vector3 MyVector = PlayerObject.transform.position - transform.position;
    float DistanceToPlayer = MyVector.magnitude;
}
```

Start with a new Vector3 made from subtracting our current position from the position we're headed toward. Then to get the magnitude of that vector, we create a float called DistanceToPlayer and set that to the MyVector.magnitude. If you remember anything from math class, some of this should sound familiar.

Now we have data to make use of with some logic. We'll surround the code that moves the monster with an if statement controlled by some arbitrary number. If we are more than 3 units away from the player, then move toward him.

```
Vector3 MyVector =
    PlayerObject.transform.position - transform.position;
    float DistanceToPlayer = MyVector.magnitude;
    if (DistanceToPlayer > 3.0f)
    {
        Direction =
        Vector3.Normalize(PlayerObject.transform.position - transform.
        position);
        transform.position += Direction * 0.1f;
    }
```

# 6.15.4.1 Building Up Parameters

Now they should all stop once they get close enough to the player. Based on game design you may want to change this arbitrary distance away from the player, your monster will stop. It's time to start breaking out our hard numbers and making them editable.

```
Vector3 Direction;//class scoped variable
    public float AttackRange = 3.0f;
    void Update ()
    {
        Vector3 MyVector =
        PlayerObject.transform.position - transform.position;
        float DistanceToPlayer = MyVector.magnitude;
        if (DistanceToPlayer > AttackRange)
        {
            Direction =
            Vector3.Normalize(PlayerObject.transform.position -
            transform.position);
            transform.position += Direction * 0.1f;
        }
    }
```

Replace the 3f with a public float so it can easily be modified from an outside class. We may change the speed with a public float as well. It's always a good practice to change hard numbers into something that can be changed later on by a design change. Naming the variables also gives more