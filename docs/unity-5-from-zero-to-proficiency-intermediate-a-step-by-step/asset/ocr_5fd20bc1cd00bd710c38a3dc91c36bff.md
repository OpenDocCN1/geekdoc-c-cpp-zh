So let's modify the script ManageNPC accordingly:

+   - Please open the script ManageNPC.
+   - Add the following code to it:

```
public void gotHitByGrenade()
{
    print ("Hit by grenade");
    health = 0;
}
```

In the previous code, we set the health of the NPC to 0 if it has been hot by a grenade.

Now that the code is compiled correctly, we can update the prefab grenade:

+   - Please drag and drop the script Grenade on the object grenade in the Scene view (this object is deactivated at present).
+   - Select this object (i.e., grenade).
+   - Activate this object.
+   - Using the Inspector window, check that the script Grenade is now a component of the object grenade.
+   - Using the Inspector window, click on the button Apply located in the top-right corner of the Inspector window to be able to update the corresponding prefab.

![](bbox=[0.12, 0.55, 0.65, 0.66])

Figure 4-16: Updating the grenade prefab

+   - You can now deactivate this object again. It is important to apply the changes to an activated object; otherwise, if changes were applied while the object is deactivated, the object within the prefab would, in turn, also be deactivated.

> > To update a prefab, you can either update the object that was used to create the prefab, and then Apply the changes to the prefab, or select the prefab and amend it directly.

Before we can test the scene, we just need to make sure that all the targets include a rigid body, so that the explosion affects them: