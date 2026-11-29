![](bbox=[0.12, 0.09, 0.87, 0.31])

# Figure 9.49: Storing a Reference to MainCharacter_BP

First, we check our `Main` variable to see if it is valid. At first, it should fail, at which point we use `Get Owning Player Pawn` and cast its return value to `MainCharacter_BP` . Then we use the results of this cast to set the reference `Main` . We then get `Health` and `MaxHealth` and divide them to get the amount as a fraction between 0 and 1. We set the value of `Percent Output` to this value. Finally the output wire is connected to `Return Node` . If the initial `Is Valid` check succeeds, which it should after the first successful cast, then `Health` and `MaxHealth` are accessed from the `Main` variable, divided, and `Percent Output` is set. The resulting line of execution is hooked up to `Return Node` . In both cases, `Percent Output` is plugged into `Return Node` .

+   6. Press `Play` and now run over the Hazards and health pickup and watch the health bar update!

In the top right of the `UMG Editor` , there are two icons labeled `Designer` and `Graph` .

![](bbox=[0.35, 0.71, 0.65, 0.76])

# Figure 9.50: The Designer and Graph Icons

These allow you to switch between the `Graph Editor` and the `Designer` , where we dragged the progress bar onto the graph area. Click `Designer` .