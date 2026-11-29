Rotation, and Scale changes) will be performed on the overall instance.

+   3. Select one of the components from this list, such as FirstBlueprintActorMesh . With this selected, you will no longer be applying changes to the overall Actor, but to the component itself.

+   4. Change the Z component of the Rotation to 90. You will notice that the couch rotates in the same manner as before. You may be tempted to think that we just applied the same exact change to the Actor, but we haven't.

We can understand the difference by dragging in a second instance of the FirstBlueprintActor class.

![](bbox=[0.18, 0.405, 0.82, 0.625])

Figure 2.9: A Second Instance of the FirstActor class

Notice a difference? The new instance is in the original orientation, while the first instance is rotated. This is because in the Blueprint Editor for this class, the default value for the FirstBlueprintActorMesh Rotation property is (0, 0, 0). Whatever value we assign to it there, that is the value that new instances of the class will be created with when dragged into the world. Once in the world, we can further change properties on the instance, but these do not affect the class defaults for the Actor.

When we make changes to the transform of a component, these changes are applied to all the components attached to it. We can see