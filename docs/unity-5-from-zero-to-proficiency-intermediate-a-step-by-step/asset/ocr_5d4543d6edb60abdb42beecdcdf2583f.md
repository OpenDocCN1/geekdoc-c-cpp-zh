+   If this is the player, then we change the parameter canSeePlayer to true and also print a message in the Console window.

Please add the following code after the last code (i.e., at the end of the method Update).

```
if (info.IsName("IDLE"))
{
    print("We are in the IDLE state");
}
```

In the previous code:

+   Using the variable info, which points to the state of the Animator Controller, we check if the current state is IDLE; if this is the case, we just print the text “We are in the IDLE state”.

We are almost there, we just need to include the following code after the code that you have just added:

```
else if (info.IsName("FOLLOW_PLAYER"))
{
    transform.LookAt(GameObject.Find("FPSController").transform);
    if (objectInSight != "Player")
    {
        anim.SetBool ("canSeePlayer",false);
        print ("Just lost sight of the Player");
    }
    else
    {
        transform.Translate(Vector3.forward * Time.deltaTime);
    }
    print("We are in the FOLLOW_PLAYER state");
}
```

In the previous code:

+   - We follow the same method used in the previous if statement by testing if the player is in sight.
+   - We look in the direction of the player using the method LookAt.
+   - If the player is not in sight then the parameter canSeePlayer is set to false.
+   - Otherwise, the NPC will start to move towards the player at the speed of 1 meter per second.