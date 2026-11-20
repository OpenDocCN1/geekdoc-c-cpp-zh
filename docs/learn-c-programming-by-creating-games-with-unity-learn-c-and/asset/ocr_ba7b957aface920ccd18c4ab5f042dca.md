}
In the previous code:

We declare a function called
This function, when called, adds a vertical force to the player to simulate a jump.
It also sets the variable isOnGround to false.

Last but not least, please add the following code to the Update function (new code in bold):

```
void Update ()
{
if (Input.GetKeyDown (KeyCode.Space) && isOnGround) Jump();
}
```

In the previous code, we detect when the player has pressed the Space
in this case, we check that the player is on the ground and we then call the
function jump accordingly.

Please save your script, check that it is error-free, and drag and drop it
on the object called player in the Hierarchy window.

At this stage, we just need to create a tag for the ground.

Please select the object called ground in the
In the Inspector window, click on the drop-down menu called to the right
of the label called as illustrated in the next figure.

![](bbox=[0.12, 0.77, 0.58, 0.84])

Figure 4-8: Creating a tag