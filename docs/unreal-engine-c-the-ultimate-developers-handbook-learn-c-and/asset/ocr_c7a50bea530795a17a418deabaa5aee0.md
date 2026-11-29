Notice that we don't place semicolons at the end of lines with UPROPERTY macros. Our first variable, ActorLifetime , we designate to be VisibleAnywhere , which means we can see the property on the Blueprint (once we create it) in the Details panel, as well as in the Details panel for an individual instance of the Actor in the game. The second variable, ActorLevel , we designate to be EditAnywhere , which means we can not only see the value in the Details panel for the Blueprint as well as in the Details panel for an instance in the game, but we can change it from the Details panel as well. Also notice that we don't use the int data type for our integer. We use int32 , a special type which ensures that the integer will be 32 bits. This is because the int type may or may not be exactly 32 bits, depending on the system on which the game is deployed. Specifying the size makes the game more portable (capable of running on multiple platforms).

ActorLifetime is a float , and for it to represent the lifetime of the Actor , we'll need to update it. Tick is the perfect function in which to do this.

+   2. Add this line to the Tick function:

```
ActorLifetime += DeltaTime;
```

This will result in ActorLifetime being updated each frame, incremented by the length of time passed since the previous frame.

To see these variables exposed to Blueprints, we will need to create a new Blueprint based on the FirstActor C++ class.

+   3. In the Content Browser , find FirstActor , right-click on it, and select Create Blueprint Class Based on FirstActor . Call this FirstActor_BP and select the Chapter5 folder. The Blueprint Editor for this Actor will automatically pop up. In the Details panel, under the First Actor section, notice the two variables we exposed to Blueprints as shown in the following screenshot: