# CREATING NEW PREFABS

Now that all works well, we could create prefabs with some of the objects that we may reuse later on.

We can then create groups of objects:

+   - Please rename the Canvas object UI (assuming that you have created all the UI objects within this canvas); Unity usually includes all UI elements within the same canvas object by default.
+   - Create a prefab with the object UI (by dragging and dropping this object to the Project window) so that its elements can be reused in a different scene.
+   - You can also create a new prefab based on the object FPSController (its default name will be FPSController; please keep this name for the prefab for now). When you do so, make sure that you create this prefab in the folder called Assets or another folder of your choice, so that you can identify and use this particular prefab easily later on.

> If you have made any modifications to the objects npc_guard, you can update its corresponding prefab also.

After playing the scene you may notice that the gun may always be active for some of the NPCs; this may be, in part, due to the fact that, when we created our scene initially, there was only one NPC and also only one gun; so the following code made perfect sense:

```
gun = GameObject.Find("hand_gun"):
```

However, as we add more NPCs, there will inevitably be more characters, hence more objects with the name hand_gun. So we need to make sure that when we activate or deactivate a gun, the object that we manipulate is in this case a child of the NPC to which the script ControlNPCFSM is attached. To do so, we just need to replace the previous code, in the script ControlNPCFSM, with the following code:

```
gun = transform.Find("hand_gun").gameObject;
```

In the previous code, we specifically target the object named hand_gun, which is a child of the NPC to which the script is attached.

Please modify the script, save it, and test the scene.