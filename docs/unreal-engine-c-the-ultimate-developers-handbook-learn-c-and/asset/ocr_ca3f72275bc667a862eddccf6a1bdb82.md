```
UBlackboardComponent* AEnemyController::GetBlackboard()
{
    return BlackboardComponent;
}
```

Now we are ready to create a Blueprint based on our *EnemyController* class. Create a Blueprint based on this class called *EnemyController_BP* and place it in the *Chapter12* folder.

Open *Enemy_BP* and in the **Details** panel, search for “AIController” and click on the dropdown for AI Controller Class. Select *EnemyController_BP* . We now have our AI Character class and AI Controller class set up. It’s now time to take a look at Behavior Trees and see how the various types of nodes work so we can create some AI Logic to control our AI Character!

# # Behavior Trees and Different Nodes

The Behavior Tree contains nodes, like the **Event Graph** in an Actor’s Blueprint. However, the nodes in a Behavior Tree function differently than the nodes in the **Event Graph** . Behavior Tree nodes are arranged in a hierarchical tree structure where child nodes are connected to parent nodes by branches. Each node is meant to attempt a specific task and it will either succeed or fail. The success or failure of a node is reported to its parent through the connecting branch. This results in different behavior depending on the parent node. The different types of Behavior Tree nodes are listed as follows:

+   - **Root Node** : Every Behavior Tree has a Root Node. The Root Node is where the Behavior Tree logic begins. When the tree fails, logic returns back to the Root Node and the execution of nodes is started over.
+   - **Task Nodes** : Tasks are simple actions that an AI can perform. Moving to an object is an example of an action performed via a Task.
+   - **Service Nodes** : A service node performs an action repeatedly. It can be set to fire off at a specific rate, for example, every