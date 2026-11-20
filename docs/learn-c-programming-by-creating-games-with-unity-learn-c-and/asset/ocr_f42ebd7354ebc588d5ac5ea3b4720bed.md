We define a function called
This function initially detects the position of the player at the start of the
game; since the player is initially on the ground, this will ensure that the
obstacle will be created just above the ground.

Note that we access a variable called initialPosition that we yet have to
create in the script

This position, stored in the variable is then used to determine the position
of the obstacle that will be located to the right of the player.

Please save your script.

Last but not least, we need to initialize the variable initialPosition for
the script

Please open the script

Add the following code to it (new code in bold):

```
public Vector3 initialPosition;
void Start ()
{
initialPosition = transform.position;
}
```

In the previous code:

We declare a variable called
We then set this variable to the position of the player at the start of the
game.

Note that the variable initialPosition is public, so it will be accessible from
outside the script, including from the script called