The Movement() function is portable. If you copy the function into another class, you have made reusable code. As any programmer will tell you, you should always write reusable code. The function operates mostly on its own. It relies on very few lines of code outside of the function. There are no class scoped variables it's depending on, so you need to only copy the lines of code existing in the function.

This function is not completely without any external dependencies. The Input.GetKey function does rely on the UnityEngine library, but there are ways to reduce this even further. To figure out other ways to reduce complexity and dependencies, we need to learn more tricks.

Wherever you need to read input and return a Vector3 move something, you can use this function. Copy and paste the function in any class, and then add the transform.position += Movement(); into the Update() function of that object, and it will move when you press the WASD keys.

# ## 6.2.5 What We've Learned

The earlier discussion was an introduction to arguments and return values. We started to learn a bit about how to use members of classes and how to find them. There's still a lot more to learn, but I think we have a pretty good start and enough of a foundation to build on by playing with things in the game engine.

It's time to start having functions talk to other functions, and to do this, we're going to start writing some more classes that can talk to one another. Accessing other classes is going to require some more interesting tricks, and with everything we learn, we expand the tools that we can build with.

# ## 6.3 Building a Game—Part 4

What the player sees while playing is an important part of how the game is played. Camera control is just as important as Player control. We created a simple input system to move and shoot for the player. Adding some basic camera behavior should follow.

# ### 6.3.1 ChaseCamera

If the goal is to simply have the camera follow the player we can do this with a simple script that uses the player's x and z coordinates and adds that to the camera. There are a few tricks that we need to look at to get something that works as we expect. To start we'll begin with a script that looks like the Mover script from Chapter 5.

```
```csharp
public class ChaseCamera : MonoBehaviour
{
    private GameObject _Target;
    private GameObject Target...

    private void Update()
    {
        if (Target == null)
            return;
    }
}
```
```