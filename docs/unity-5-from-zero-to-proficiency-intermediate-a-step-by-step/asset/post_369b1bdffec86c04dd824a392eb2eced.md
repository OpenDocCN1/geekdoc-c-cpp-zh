
![](img/1505e1cd164d9e83b2232566fbbd627b_241_0.png)

Figure 5-39: Setting the variables grenade and sparksAtImpact from the Inspector

- Finally, create a new UI | Text object, rename it userInfo, change its width to 400, and set its position to the bottom-left corner of the screen; for example (-74.5, 150.5, 0).

To move the Text UI component you can temporarily switch to the 2D mode, this will display the screen boundaries (i.e., white rectangle) and make it easier to position the Text UI component. To activate or deactivate the 2D mode, you can click on the 2D icon located below the tab labeled scene, as described on the next figure.

![](img/1505e1cd164d9e83b2232566fbbd627b_241_1.png)

- Drag the audio clip gunshot to the object FirstPersonCharacter. Also ensure that its option Play on Awake is set to false (i.e., after selecting the object FirstPersonCharacter and displaying its properties in the Inspector).

- Create a new empty object, rename it launcher, add it as a child of the object FirstPersonCharacter, and set its position to (0, 0.2, 0).

- Play the scene; you should be able to use the different weapons, including the grenades, and to also see the number of ammunitions available.

Next, we will make it possible for the player to collect ammunitions:

- Drag and drop the script ManageCollisionWithPlayer2 from the project window to the object named FPSController.

- Open this script and change its code as follows (new code in bold):

```
void OnControllerColliderHit (ControllerColliderHit hit)
{
transform.GetChild(0).GetComponent<ManageWeapons2>().manageCollisions(hit);
}
```

- The modification is necessary at this stage, as the other script that manages the weapons has changed name (from ManageWeapons to ManageWeapons2).

- Locate the prefabs ammo_auto, ammo_grenade, and ammo_gun in your project (i.e., by searching for the word ammo in your Project window), and drag and drop them several times from your project to the scene, so that it creates new ammos in the scene.

- Please play the scene and check that you can pick-up different types of ammos and that the ammunition levels are updated accordingly.

At this stage, we have successfully recycled the code created in the previous chapter to add weapons to our character. The next phase will now involve applying damage to the NPCs when they are hit.

- Please drag and drop the script ManageNPC2 on the object NPC1.

- Remove the component ManageNPC from the object NPC1 (i.e., right-click on the component and select Remove Component).

- Select the object NPC1 and, using the Inspector, set the smoke variable for the attached script ManageNPC2 to the prefab smoke (i.e., click on the circle to the right of the variable smoke and search/select the prefab smoke).

Last but not least, we need to add colliders to the NPC. At present, the ray casting generated from the player will not detect the NPC because this NPC has no colliders yet. So we will create a collider for the NPC accordingly:

- Please select the object NPC1.

- Change its tag to target.

- Then select Component | Physics | Capsule Collider. This will add a capsule collider to the NPC.

- Modify the attributes of this capsule collider using the Inspector window as follows: Center (0, 0.82, 0), Height (1.75), and leave the other options as default.

After making these changes, play the scene, and check that after firing twice or more at the NPC, it disappears.

You may notice, however, that the grenade does not impact on the NPC; this is because the grenade object is linked to the script Grenade.cs, which needs to be updated.

- Please select the prefab grenade from the Project window.
- Deactivate or remove its script component Grenade.cs.
- Drag and drop the script Grenade2.cs to this object, so that it becomes a component of the grenade prefab.
- Set the variable explosion for this component (Grenade2.cs) to the prefab explosion.

Finally, open the script Grenade2.cs, and change its code as follows (new code in bold). You can replace the code that was previously within the for loop with the next code.

```
for (int i = 0; i < colliders.Length; i++)
{
    if (colliders [i].gameObject.tag == "target")
    {
        GameObject objectTargeted = colliders [i].gameObject;
        objectTargeted.GetComponent<ManageNPC2>().gotHitByGrenade();
    }
}
```

In the previous script, we check whether the objects within range have a tag called target; if this is the case, we then access its script and apply damage.

After making this change, please save your script and test the scene. Using the guns or grenades, you should be able to neutralize the NPC now.

## ADDING ANIMATIONS FOR MORE REALISM

Ok. So we can now use our weapons to neutralize the NPC, and it works well; however, we could add more realism to the animations. For example, every time the NPC is hit, we could play an animation; when its health is low, we could also play an animation that shows this NPC falling to the ground. All it takes is to create states (e.g., HIT or DIE), then detect whether the player is hit, and switch to the corresponding states.

So let's get started; first we will create the two additional states:

- Please select the NPC (NPC1).
- Open the Animator window.
- Create two states called HIT and DIE.
- Create two new parameters: gotHit (type = Trigger) and lowHealth (type = Boolean).

> You will notice that we use a Trigger variable here (gotHit); this is because this parameter will switch back to false after it has been set to true. In other words, this state HIT will last for a short period of time and this variable (gotHit), because it is true just for a moment, will switch back to its original value right after that. So it makes more sense to use a Trigger parameter rather than a Boolean, as the NPC will get hit (this will last for a short moment) but will not remain in this state for a long time.

Please apply the following animations to the states created:

- State = HIT; animation = hit_reaction.
- State = DIE; animation = dying.
- You don't need to loop these animations, so no modification of the corresponding clips is necessary for now.

We just need to create the transitions now; please create the following transitions:

- From HIT to DIE: lowHealth = true.
- From HIT to ATTACK_CLOSE_RANGE: withinArmsReach=true && lowHealth = false.

To include several conditions for a transition, additional transitions can be provided using the + sign in the bottom-right corner of the section Transition, in the Inspector window.

![](img/1505e1cd164d9e83b2232566fbbd627b_245_0.png)

Figure 5-40: Adding conditions for transitions

To delete a condition, you can simply click once on the = sign to the right of the variable and then press the – sign located in the bottom-right corner of the window.

- From Any State to HIT: gotHit. The state Any State is already present in the Animator by default, and you can move it by dragging and dropping it to the location of your choice.

- After you have created these states, parameters and transitions, the Animator window may look as follows:

![](img/1505e1cd164d9e83b2232566fbbd627b_245_1.png)

Figure 5-41: New states and transitions

- Once this done, you can check that these transitions work by just playing the scene, displaying both the Animator and the Scene views simultaneously, and clicking on the parameters and lowHealth and then gotHit in the Animator window.

- First you can change the **gotHit** variable, the **NPC** should be ducking slightly (as per the next figure); then set the variable **lowHealth** to true, set the variable **gotHit** again and the NPC should start to fall down.

| Figure 5-42: The NPC is hit | Figure 5-43: The NPC falls down (part 1) | Figure 5-44: The NPC falls down (part 2) |
|---|---|---|
| [Illustration] | [Illustration] | [Illustration] |

So after checking that these transitions work well, we need to link them to the game. So the process will be to detect when the **NPC** is hit, and set the parameter **gotHit** or **lowHealth** based on its **health**.

- Please open the script **ControlNPCFSM**.

- Add the following lines of code within the class (e.g., at the end of the class, just before the last closing curly bracket).

```
public void setGotHitParameter()
{
    anim.SetTrigger("gotHit");
}

public void setLowHealthParameter()
{
    anim.SetBool("lowHealth", true);
}
```

In the previous code:

- We create two member methods.

- In the first method, we set the **Trigger** variable **gotHit**.

- In the second method, we set the **Boolean** variable **lowHealth** to true.
