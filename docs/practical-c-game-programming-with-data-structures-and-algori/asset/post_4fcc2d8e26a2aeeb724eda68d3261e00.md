
- Decorator nodes modify the behavior of other nodes, often by adding conditions or altering the flow of execution.
- Blackboard is an important concept in BTs. It acts as a shared memory storage system that holds information relevant to the BT's decision-making process. The blackboard stores variables, such as the NPC's position, target, health, or the state of the environment, which can be accessed and modified by nodes throughout the tree. This allows the tree to make decisions based on dynamic conditions, enabling more flexible and adaptive behaviors.

BTs combine different types of nodes along with a shared blackboard and enable NPCs to make complex decisions according to changing conditions in the game world.

## Example of a BT

Let's use a simple BT example (see Figure 9.3) to illustrate how an NPC leverages the BT to make decisions:

![](img/175d555d71dc6eb73bedfa229b3f8dfe_321_0.png)

Figure 9.3 - A BT used for the NPC decision-making

Now, let's understand the working of the BT in Figure 9.3.

The root node of the BT is a Selector node. During game updates, the evaluation begins at the root node and proceeds from the leftmost child node (Guard) to the rightmost child node (Sequence). If the Guard node succeeds, the Selector node also succeeds; otherwise, the Sequence node is evaluated.

The Guard node calculates the distance between itself and the player. It succeeds if the player is within a specified range; otherwise, it fails.

If the **Guard** node fails, the next child (which, in this case, is the **Sequence** node) begins its evaluation. The **Sequence** node also processes its children sequentially, starting with the leftmost node (**GotoHero**) and proceeding to the rightmost node (**Attack**). The sequence evaluation terminates and returns a failure as soon as any child node fails.

The **GotoHero** node controls the character's movement toward the player and checks whether the player is within attack range. If the player is outside the attack range, the node fails. However, when the player enters the attack range, the node succeeds.

When the **GotoHero** node succeeds, the sequence proceeds to the next node, the **Attack** node, which directs the NPC to execute an attack.

This process repeats with each frame update, continuously refreshing the NPC's state.

## Implementation of a BT

Now that you should have some idea about how the BT works, let's explore the code implementations for more details.

First, we need to create a TreeNode class to serve as the base for other node types:

```
typedef enum
{
    BT_SUCCESS,
    BT_FAILURE,
    BT_RUNNING,
} ETreeStatus;

class TreeNode
{
public:
    TreeNode() : _BT(nullptr) {}
    TreeNode(BehaviourTree* BT);
    virtual ~TreeNode();
    virtual ETreeStatus Update(float DeltaTime);
    BehaviourTree* GetBehaviourTree() { return _BT; }

protected:
    BehaviourTree* _BT;
};
```

Next, we can define the subclasses, starting with the composite class and its child classes, Sequence and Selector, as shown in Figure 9.4. Following that, we can implement the task classes, as shown in the following class diagram:

![](img/175d555d71dc6eb73bedfa229b3f8dfe_323_0.png)

## Figure 9.4 – BT nodes class diagram

For the declarations of the TreeNode subclasses, refer to the following C++ code:

```
class CompositeNode : public TreeNode
{
protected:
    vector<std::shared_ptr<TreeNode>> _children;
public:
    void AddChild(shared_ptr<TreeNode> childNode);
};
class Sequence : public CompositeNode
{
public:
    ETreeStatus Update(float DeltaTime) override;
};
class Selector : public CompositeNode
{
public:
    ETreeStatus Update(float DeltaTime) override;
};
```

In the above class declaration code, the CompositeNode class contains a vector variable, _children, which holds its child nodes. It also includes an AddChild function for adding child nodes. The implementations of the AddChild function and the Update functions for the two subclasses, Sequence and Selector, are provided as follows:

```
void CompositeNode::AddChild(std::shared_ptr<TreeNode> childNode)
{
    _children.push_back(childNode);
}
```

```
ETreeStatus Sequence::Update(float DeltaTime)
{
    for (const auto& child : _children)
    {
        ETreeStatus status = child->Update(DeltaTime);
        if (status == BT_FAILURE || status == BT_RUNNING)
        {
            return status;
        }
    }
    return BT_SUCCESS;
}
```

```
ETreeStatus Selector::Update(float DeltaTime)
{
    for (const auto& child : _children)
    {
        ETreeStatus status = child->Update(DeltaTime);
        if (status == BT_SUCCESS || status == BT_RUNNING)
        {
            return status;
        }
    }
    return BT_FAILURE;
}
```

The implementations of the task functions will be covered in the Demo09b: Using FSM and BT to control the NPC section.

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
    _blackboard.Player = Player;
    _blackboard.Velocity = Vector3Zero();
    _blackboard.WalkSpeed = 1.5f;
    _blackboard.MaxSpeed = 3.0f;
    //Build up the behaviour tree
    _root = make_shared<Selector>();
    _root->AddChild(make_shared<GuardTask>(this));
    auto sequence = make_shared<Sequence>();
    sequence->AddChild(make_shared<GotoHeroTask>(this));
    sequence->AddChild(make_shared<AttackTask>(this));
    _root->AddChild(sequence);
}

void BehaviourTree::Update(float DeltaTime)
{
    //Calculate the distance from the player and the enemy
    _blackboard.DistanceFromPlayer = Vector3Distance(_blackboard.NPC->Position, _blackboard.Player->Position);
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

- 1. It calculates the current distance between the player and the NPC and stores this value in the blackboard. This distance information helps the enemy NPC determine whether to chase the player or execute an attack.
- 2. It updates both the BT and the FSM, ensuring smooth transitions between animations for the NPC.
- 3. The final step is performing the steering process.

The steering process is used to control and adjust the NPC’s movement. One apparent outcome is that it prevents characters from overlapping with one another. Let’s explore how this process works in the next section.

## Steering for movement

Steering behaviors are widely used in games to manage the dynamic and smooth movement of characters, such as NPCs or vehicles. Typical steering behaviors include tasks such as seeking, fleeing, arriving, and wandering, where an AI character adapts its movement based on environmental factors or specific objectives.

To better understand how steering controls an NPC’s movement and maneuvering, we use Figure 9.5 to illustrate an example of an NPC avoiding overlapping with the player character:

![](img/175d555d71dc6eb73bedfa229b3f8dfe_327_0.png)

Figure 9.5 – An NPC steering move example

Let’s understand what’s going on in Figure 9.5, as follows:

- 1. a: Both the player and the NPC are moving at speeds Vp and Vn, respectively, and their paths intersect, leading to a potential collision.
- 2. b: When the player and NPC come close enough to block each other’s movement, a push-away velocity (Vpush) is applied to the NPC to resolve the obstruction.
- 3. c: The player continues moving along its path, while the NPC is pushed to the right to clear the way for the player. The push-away velocity (Vpush) remains applied to the NPC until it has completely moved away from the player.
