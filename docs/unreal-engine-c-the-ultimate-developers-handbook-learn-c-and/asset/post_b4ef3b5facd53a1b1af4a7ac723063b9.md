
![](img/a1b5599f48baeb859393ce93e4e978a5_486_0.png)

Figure 12.30: Splitting the Logic with a Selector Node

Now, since the Selector node executes child branches from left to right until one succeeds, the top Selector node will first attempt its leftmost child branch, and if it succeeds, the rightmost branch (with all of the patrolling code) will not even be executed. If the leftmost child branch fails, however, then the rightmost branch will be executed.

We can ensure that the top Selector’s left and right child branches succeed or fail based on the values of our Blackboard Key values. For example, the Blackboard Key TargetActor will only be set once the Main Character overlaps with the AI Character’s AgroSphere. When the Main Character stops overlapping with the AgroSphere, the Blackboard Key TargetActor will not be set (because we set it to nullptr in AgroSphereOverlapEnd).

To place a condition on a particular Behavior Tree node to determine whether or not it should be executed, we have the Decorator.

## Placing Decorators on Nodes

We only want the patrolling behavior to be executed if the TargetActor Blackboard Key has a value set. To ensure this, right-click on the Sequence node and select Add Decorator -> Blackboard. Now the Sequence node should appear as follows:

![](img/a1b5599f48baeb859393ce93e4e978a5_487_0.png)

Figure 12.31: Adding a Decorator to the Sequence Node

Now left-click on the blue portion that says Blackboard Based Condition. We are now ready to configure our Decorator.

## Configuring a Decorator

Decorators are sort of like if statements in C++. They can check conditions and determine the flow of logic in the tree.

- 1. With the Decorator selected, take a look at the Details panel. You will see the sections Flow Control, Blackboard, and Description.

- 2. The Description section has an item called Node Name, which is set to “Blackboard Based Condition” by default, can be changed. Change it to “TargetActor Not Set”.

- 3. The Blackboard section determines what is being checked. The Blackboard Key item has a dropdown from which you can select which Blackboard Key value to check. Make sure this is set to TargetActor. The Key Query item can be set to Is Set or Is Not Set.

Set it to Is Not Set. This way, if TargetActor is not set, the condition will succeed and the Sequence will be executed. If TargetActor is set, the condition will fail and the Sequence will not be executed. As you can see, the Decorator behaved much like an if statement in C++. We want our AI Character to patrol when the TargetActor key is not set.

The Flow Control section has a couple of options that determine how the Decorator behaves. The Observer Aborts item can be set to None, Self, Lower Priority, or Both.

- Setting Observer Aborts to Self will cause the node to which the Decorator is attached to abort when the state of the Decorator changes. If the node aborts, none of its children will be executed. This also means that the node will fail.

- Setting Observer Aborts to Lower Priority will result in the nodes with higher ID numbers to fail. So if the Sequence node has an ID of 3 (the number at the top-right of the node) and its children have ID numbers that are higher than 3, all of the child nodes will fail.

- Setting Observer Aborts to Both will cause both the node to which the Decorator is attached and nodes with higher ID numbers to fail, and setting it to None doesn’t cause anything to abort.

- 4. Choose Self so that the node will fail upon the evaluation of the condition.

The Notify Observer item determines how you would like to restart the node. If you would like to restart the node every time the Blackboard Key value changes (in this case, the TargetActor), set this item to On Value Change. To restart based on the result of the condition being evaluated, set this item to On Result Change.

- 5. We will choose On Result Change so the restart will occur when the condition check result is evaluated.

- 6. Next, we will place a Decorator on the bottom-left Selector Node, which is the left-most child of the top Selector node. Right-click on it and choose Decorator -> Blackboard.

- 7. In the **Description** Section, change the `Node Name` to “TargetActor is Set.” The rest of the settings will be identical to those in the `TargetActor Not Set Decorator` except for the `Key Query` item, which will be set to `Is Set`. This way, the `Selector` will execute only if the `TargetActor` Blackboard Key value is set.

We now have a node that will execute when the `TargetActor` Blackboard Key is set. What do we want to do in this case? Well, if `TargetActor` is set, it means the Main Character is inside the AgroSphere. If the Main Character is not close enough to attack (it isn’t inside the `AttackSphere`) the AI Character should chase the Main Character. But if the Main Character is close enough to attack, the AI Character should attack. Thus we must perform another check to see if the Main Character is inside the `AttackSphere`. If not, the AI Character should chase the Main Character. We will thus add another custom Task for making the AI Character move toward the Main Character while also setting the `bIsAccelerating` Boolean to the correct value. This will be similar to the `BTT_EnemyMoveToLocation` custom task we created in which we made the AI Character move to a location, except we will make the AI Character move to a target (the Main Character) instead of a static location in space.

## Adding a Move To Target Behavior Tree Task

Our Move To Target Behavior Tree Task will be similar to `BTT_EnemyMoveToLocation`, except it will be designed to move the AI Character toward the Main Character, rather than to a static location.

- 1. Create a new Task based on `BTTask_BlueprintBase`. Call it `BTT_EnemyMoveToTarget`. Open this Task Blueprint. Add three new variables: A `Blackboard Key Selector` called `TargetActor`, an `EnemyController_BP` called `EnemyController`, and an `Enemy_BP` called `Enemy`. Make sure to click the eye icon next to `TargetActor`; it will be visible and editable from within the Behavior Tree.

- 2. Just like we did in the `BTT_EnemyMoveToLocation` Task, we will be ensuring our `EnemyController` and `Enemy` variables have valid values:

![](img/a1b5599f48baeb859393ce93e4e978a5_490_0.png)

Figure 12.32: Setting the EnemyController and Enemy Variables

- 3. Drag Enemy out onto the graph from the Variables section in the My Blueprint panel to get Enemy, then call Set Is Accelerating. Check the box so we are setting the `bIsAccelerating` Boolean to true. Now, hook up the Is Valid pin from the IsValid node (checking Enemy) as well as the exit pin from the Set Enemy node both into the call to Set Is Accelerating.

Next, we will be calling AI Move To. The difference this time is that we won't be plugging in a value for the Destination input. Instead, we will be plugging in a value for the Target Actor input, as shown in the following figure.

![](img/a1b5599f48baeb859393ce93e4e978a5_490_1.png)

Figure 12.33: Calling AI Move To with a Target Actor Instead of a Destination Vector

- 4. Notice that we are getting the TargetActor, calling Get Blackboard Value as Object (instead of Vector) and casting it to Actor. Notice that the Cast node doesn't have input or output executing pins.

This is called a BlueprintPure node. You can convert a regular Cast node to BlueprintPure by right-clicking on it and selecting Convert to pure cast. Do this with the Cast to Actor node. Connect its output As Actor value to the Target Actor input in AI Move To.

- 5. Finally, we have our On Success and On Fail exit pins hooked up to calls to Set Is Accelerating. For On Success, we have the checkbox for Accelerating unchecked, so the AI Character will not run. For On Fail, the checkbox for Accelerating is checked, so the AI Character will run. The success case is followed by a call to Finish Execute, passing in true for Success. The fail case, however, is hooked up to a Finish Abort. This way, we won't risk the AI Move To functionality triggering a success and setting Is Accelerating back to false. Make sure the Boolean checkboxes in these function inputs match those in the above figure. Compile and Save the Blueprint.

- 6. Now we are ready to use our new Task. In the Behavior tree, drag off of the bottom-left Selector with the TargetActor is Set Decorator, and choose Tasks -> BTT Enemy Move to Target. Click on this node to select it and in the Details panel, make sure the Target Key item is set to TargetActor. This will ensure that the Blackboard Key Selector variable we added inside the BTT_EnemyMoveToTarget Blueprint is set to the actual Blackboard Key value. If you don't see it as an option, go back to the Blueprint and make sure the eye icon next to it is activated.

- 7. Next, we will place a decorator on the BTT_EnemyMoveToTarget Task to make sure the Main Character is not inside the AttackSphere. Add a Decorator just like we did with the Selector and Sequence nodes. The settings will be the same, except the Blackboard Key item will be set to InAttackRange, the Node Name will be changed to “Is Not in Attack Range” and the Key Query will be set to Is Not Set. This way, if the Main Character
