+   2. First, we will need a Nav Mesh in this level. From the **Modes** panel, drag in a Nav Mesh Bounds Volume. Make sure it is large enough for the entire map. You can change the camera speed to its maximum and zoom out to see the entire level from the sky and make sure the volume encompasses the entire level.

![](bbox=[0.193, 0.241, 0.803, 0.57])

Figure 13.1: The Nav Mesh Bounds Volume Covering the Whole Map

+   3. Now, let's place some enemies throughout the level. From the *Chapter12* folder, drag in a few instances of *Enemy_BP*. Select the Vector widgets and move them to appropriate patrol points. You will need to make sure they are not in locations that the Enemy will not be able to reach due to obstacles it cannot get past (unless you place a Nav Link Proxy).

+   4. Place any number of obstacles, pickups, and hazards you would like to have in your game. For the mesh assets, you can easily replace them with assets that your game project contains. For example, open *FloorSwitch_BP* and select *Door*. Change the *Static Mesh* item from *Shape_Cube* to *SM_Slums_Wall_02k*, which came with the *Soul Cave* map. Select