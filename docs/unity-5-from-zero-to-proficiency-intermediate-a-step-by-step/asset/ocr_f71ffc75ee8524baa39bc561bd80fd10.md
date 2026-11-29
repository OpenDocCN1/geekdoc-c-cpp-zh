+   - Click the button labeled **Import**, to import all assets included in this package.
+   - Once the import is complete, a new folder called **ParticleSystems** will be created for these assets in the folder **Standard Assets**, as described in the next figure.

![](bbox=[0.12, 0.17, 0.73, 0.36])

Figure 3-24: Importing the ParticleSystems package (part 2)

At this stage, we can use these new assets so that an explosion can be instantiated at the point of impact.

+   - Select the object called **ball** in the **Hierarchy** window.
+   - Check in the **Inspector** that the script **CollisionWithProjectile** is listed as a component for this object.
+   - Using the **Project** window, navigate to the folder **Assets | Standard Assets | ParticleSystems | Prefabs** and drag and drop the prefab called **explosion** to the field called **explosion** from the script attached to the object called **ball**.

![](bbox=[0.12, 0.625, 0.85, 0.8])

Figure 3-25: Adding a prefab for the explosion (part 1)