Now that we have a behavior tree, it's time to start adding some nodes so that our Enemy will be able to perform actions.

# # Setting Up Patrolling Behavior

The first thing we will program our Enemy to do is to patrol.

+   1. In EnemyBehaviorTree , the **Behavior Tree** Graph, left-click and drag off of the bar at the bottom of the Root Node and release. Select `Sequence` .

![](bbox=[0.31, 0.295, 0.69, 0.56])

Figure 12.15: Adding a Sequence Node

Remember, Sequence nodes fire off child branches from left to right until one of them fails. Drag off of the bar at the bottom of the Selector node and click the dropdown next to `Tasks` . You will see that there is a list of pre-made Tasks that we can choose from. Remember, Tasks perform an action.