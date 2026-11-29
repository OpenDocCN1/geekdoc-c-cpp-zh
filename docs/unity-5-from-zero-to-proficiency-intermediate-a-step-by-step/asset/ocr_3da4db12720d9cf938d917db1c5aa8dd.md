For now, we just need to add three more launchers; for this purpose, we will create a prefab for the launcher and reuse this prefab to create the three additional launchers.

+   - In the **Project** window, select the folder **launcher**, or any other folder that you have created for the items created in this scene.
+   - Select the object **launcher** in the **Hierarchy** window.
+   - Drag and drop this object to the **launcher** folder (or the **Assets** folder).
+   - This will automatically create a prefab, as illustrated on the next figure.

![](bbox=[0.11, 0.28, 0.45, 0.485])

Figure 3-34: Creating a launcher prefab

+   - Now we can deactivate the **launcher** object that is in the scene.
+   - Drag and drop the **launcher** prefab on the scene four times to create four launchers.
+   - This should create four launchers named **launcher (1)**, **launcher (2)**, **launcher (3)**, and **launcher (4)**.
+   - Include the four launchers between the start and the end of the level.

If you look at the properties of one of these launchers, you may notice that the target is not set, so we will need to do this for all launchers.

+   - Select all four launchers in the **Hierarchy** window (using `CTRL + click` or `CTRL + Shift + click`).
+   - Drag the **ThirdPersonController** from the **Hierarchy** window to the **target** variable for the script **LaunchProjectile** present in the **Inspector** window. Because we have selected the four launchers, the target will be set for these four objects simultaneously.
+   - So that it is easier to locate the different objects that make up this scene from the y-axis (i.e., from above), you can create two new **Materials** (e.g., blue) and apply these to the