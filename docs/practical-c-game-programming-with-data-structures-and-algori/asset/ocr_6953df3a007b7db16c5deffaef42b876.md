Now, let's move on to the final step—defining the BehaviourTree class and the Blackboard class:

```
class Blackboard
{
public:
    float DistanceFromPlayer;
    SceneActor* NPC;
    EnemyFSM* FSM;
    SceneActor* Player;
    Vector3 Velocity;
    float WalkSpeed;
    float MaxSpeed;
};
...
class BehaviourTree
{
private:
    Blackboard* _blackboard;
    shared_ptr<Selector> _root;
private:
    void Steering(float DeltaTime);
public:
    BehaviourTree(SceneActor* NPC, EnemyFSM* NPC_FSM, SceneActor* Player);
    void Update(float DeltaTime);
    Blackboard& GetBlackboard() { return _blackboard; }
};
```

The BehaviourTree class holds the instance of Blackboard, which serves as a container for shared data and the root node of the tree. The GetBlackboard function provides an interface for nodes to access the blackboard.

Now, let's take a closer look at the function implementations of the BehaviourTree class:

```
BehaviourTree::BehaviourTree(SceneActor* NPC, EnemyFSM* NPC_FSM,
SceneActor* Player)
{
    //Initialize the blackboard
    _blackboard.NPC = NPC;
    _blackboard.FSM = NPC_FSM;
```