```
_blackboard.Player = Player;
_blackboard.Velocity = Vector3Zero();
_blackboard.WalkSpeed = 1.5f;
_blackboard.MaxSpeed = 3.0f;
//Build up the behaviour tree
_root = make_shared<Selector>();
root->AddChild(make_shared<GuardTask>(this));
auto sequence = make_shared<Sequence>();
sequence->AddChild(make_shared<GotoHeroTask>(this));
sequence->AddChild(make_shared<AttackTask>(this));
_root->AddChild(sequence);
}

void BehaviourTree::Update(float DeltaTime)
{
//Calculate the distance from the player and the ememy
_blackboard.DistanceFromPlayer = Vector3Distance(_blackboard.NPC->
>Position, _blackboard.Player->Position);
//Update the tree
_root->Update(DeltaTime);
//Update the finite state machine for animation control
_blackboard.FSM->Update(DeltaTime);
//Steering process
Steering(DeltaTime);
}
```

The BehaviourTree constructor is responsible for initializing the blackboard and constructing the tree by adding child nodes. This setup ensures that the tree structure is ready for evaluation during game updates.

The Update function performs the following tasks:

+   1. It calculates the current distance between the player and the NPC and stores this value in the blackboard. This distance information helps the enemy NPC determine whether to chase the player or execute an attack.
+   
+   2. It updates both the BT and the FSM, ensuring smooth transitions between animations for the NPC.
+   
+   3. The final step is performing the steering process.