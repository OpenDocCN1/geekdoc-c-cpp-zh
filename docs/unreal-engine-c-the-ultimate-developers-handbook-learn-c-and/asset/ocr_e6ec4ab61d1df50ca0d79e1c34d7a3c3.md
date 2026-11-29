SaveGame and LoadGame . Now when we click the SaveGame and LoadGame buttons, the Health , MaxHealth , WorldLocation , and WorldRotation values should be saved and loaded, respectively.

Now press Play and test this out! Run to a location in the world, take note of the health bar value, and press Q to bring up the pause menu. Click Save Game . Now run to another location, hit a Hazard or health pickup to change the Health value, then press Q to bring up the pause menu, and press Load Game . The Character should go back to the saved location and rotation, and the health bar should go back to its saved value!

# Summary

We covered quite a lot in this chapter. First, we learned how to create Anim Montages and call the Montage_Play function to play animations outside of the Animation Blueprint . We learned how to blend animations so that the Character can continue running from the waist down and play the attack animation from the waist up.

We learned about Anim Notifies , which create events that will be fired when certain points in an animation are hit. We also learned how to create health pickups and hazards — gameplay mechanics that affect the Character's health in a positive or negative way. This also gives us as developers the ability to create any type of pickup we wish, since we know how to use Overlap Events and can use the Destroy function to delete the objects once they are picked up.

We then learned how to create floor switches and doors. We made a FloorSwitch class which has both a block switch and a raising door, and we made use of the Timeline node to change the values of their elevation with respect to time, according to a smooth curve on the Timeline Track .

We also created a Blueprint Native Event, which had partial implementation in C++ and partial implementation in Blueprints. We learned how to add a call to the parent version of it in Blueprints to make sure the C++ portion of the function would run.