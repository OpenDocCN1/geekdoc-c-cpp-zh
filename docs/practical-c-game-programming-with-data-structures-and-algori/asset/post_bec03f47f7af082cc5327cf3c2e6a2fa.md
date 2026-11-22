
```cpp
virtual void Update(FSM* FiniteStateMachine, float DeltaTime) = 0;
    //is called every frame
virtual ~FSMState() = default;
};
```

```cpp
class FSM
{
public:
    typedef enum
    {
        UNKNOWN = 0,
        IDLE = 2,
        ATTACK = 5,
        WALK = 10,
    } ECharacterState; //The enum of animation states
public:
    FSM(SceneActor* Character, ModelComponent* AnimController);
    virtual ~FSM();
    void SetState(ECharacterState NewState);
    void Update(float DeltaTime);
    ECharacterState GetPrevState(){ return _PrevState; }
    ECharacterState GetCurrentState(){ return _CurrentState; }
    SceneActor* GetCharacter(){ return _character; }
    ModelComponent* GetAnimController(){ return _AnimController; }
protected:
    FSMState* _States[15];//Stores the 15 animation states
    ECharacterState _PrevState = UNKNOWN;
    ECharacterState _CurrentState = UNKNOWN;
    SceneActor* _character;//The controlled character
    ModelComponent* _AnimController;
};
```

Since the FSM in this demo only handles transitions between three states—Idle, Walk, and Attack—only these three values from the ECharacterState enum are used, even though the character model includes more animations.

The two key functions are SetState and Update. The SetState function handles transitioning to a new state, replacing the current one, while the Update function simply calls the update function of the current state:

```cpp
void FSM::SetState(ECharacterState NewState)
{
    _PrevState = _CurrentState;
    _CurrentState = NewState;
    _States[_CurrentState]->Enter(this);
}

void FSM::Update(float DeltaTime)
{
    _States[_CurrentState]->Update(this, DeltaTime);
}
```

Next, we can define three states—PlayerIdleState, PlayerWalkState, and PlayerAttackState—that inherit from the FSMState class to represent the idle, Walk, and Attack states. Additionally, we'll create a dedicated state machine for the player character, named PlayerFSM, which will be a subclass of the FSM class:

```cpp
class PlayerFSM : public FSM
{
public:
    PlayerFSM(SceneActor* Character, ModelComponent* AnimController);
};

class PlayerIdleState : public FSMState
{
public:
    void Enter(FSM* FiniteStateMachine) override;
    void Update(FSM* FiniteStateMachine, float DeltaTime) override;
};

class PlayerWalkState : public FSMState
{
public:
    void Enter(FSM* FiniteStateMachine) override;
    void Update(FSM* FiniteStateMachine, float DeltaTime) override;
};

class PlayerAttackState : public FSMState
{
private:
    float _Timer = 0.0f;
public:
    void Enter(FSM* FiniteStateMachine) override;
    void Update(FSM* FiniteStateMachine, float DeltaTime) override;
};
```

The constructor of the PlayerFSM class performs three initial tasks:

- It sets the character and its animation controller to the _character and _AnimController variables.
- It instantiates the animation states for the IDLE, WALK, and ATTACK states.
- It sets the current state to IDLE.

Let's look at the implementation, as follows:

```cpp
PlayerFSM::PlayerFSM(SceneActor* Character, ModelComponent* AnimController)
    : FSM(Character, AnimController)
{
    _character = Character;
    _AnimController = AnimController;
    _States[IDLE] = new PlayerIdleState();
    _States[WALK] = new PlayerWalkState();
    _States[ATTACK] = new PlayerAttackState();
    SetState(IDLE);
}
```

Based on the code above, each state's Enter function is responsible for transitioning the character to the corresponding animation. In the Update functions, we can define conditions that trigger transitions from the current state to the next based on specific actions.

To see how actions and conditions are implemented within these state functions, let's delve into the example project, Demo9a, in the next section.

## Demo9a: Controlling character animation with an FSM

Demo9a showcases a player-controlled character. The player can navigate the character around the terrain using the WASD keys. Pressing the spacebar triggers an attack.

The screenshot below shows an animated character that the player can control to move and perform attacks. The control keys are indicated in green text in the top-left corner of the screen.

![](img/175d555d71dc6eb73bedfa229b3f8dfe_317_0.png)

Figure 9.2 – The player-controlled character based on an FSM

Building on PlayerFSM and the PlayerIdle, PlayerWalk, and PlayerAttack states defined in the earlier section, we can now implement the state functions. For the Enter functions, as mentioned previously, we simply invoke the character's animation controller's TransitionAnimation function. This ensures that the appropriate animation is played when entering each state:

```cpp
void PlayerIdleState::Enter(FSM* FiniteStateMachine)
{
    if (FiniteStateMachine->GetPrevState() == PlayerFSM::UNKNOWN)
    {
        FiniteStateMachine->GetAnimController()->SetAnimation(PlayerFSM::IDLE);
    }
    else
    {
        FiniteStateMachine->GetAnimController()->TransitionAnimation(PlayerFSM::IDLE);
    }

......

void PlayerWalkState::Enter(FSM* FiniteStateMachine)
{
    FiniteStateMachine->GetAnimController()->TransitionAnimation(PlayerFSM::WALK);
}

......

void PlayerAttackState::Enter(FSM* FiniteStateMachine)
{
    _Timer = 0.5f;
    FiniteStateMachine->GetAnimController()->TransitionAnimation(FSM::ATTACK);
}
```

Here, notice that the implementation of the Enter function in the PlayerIdleState class differs slightly from the others. This is because the IDLE state is initially set from the UNKNOWN state at the beginning, requiring a special process to handle this initial transition.

The final and crucial step is implementing the Update functions for each state. These functions handle the conditions for state transitions, which are structured based on the following matrix:

| Current State | Condition | Enter State |
|---|---|---|
| IDLE | Pressed the spacebar | ATTACK |
| IDLE | Pressed A, W, D, or S | WALK |
| WALK | Pressed the spacebar | ATTACK |
| WALK | Released A, W, D, or S | IDLE |
| ATTACK | Timeout (_Timer <= 0.0f) | IDLE |

Table 9.2 – Demo9a: State transition matrix

To change from the current state to another, we can call the SetState function of the FSM instance. To transition the character to a specific animation, we retrieve the character's animation controller from the FSM instance and invoke its TransitionAnimation function.

Here's an example of the Update function for the PlayerIdleState class:

```cpp
void PlayerIdleState::Update(FSM* FiniteStateMachine, float DeltaTime)
{
    if (IsKeyPressed(KEY_SPACE))
    {
        FiniteStateMachine->SetState(PlayerFSM::ATTACK);
        return;
    }

    SceneActor* character = FiniteStateMachine->GetCharacter();
    if (IsKeyDown(KEY_A))
    {
        character->Rotation.y = 90.0f;
        FiniteStateMachine->SetState(PlayerFSM::WALK);
    }
    else if (IsKeyDown(KEY_W))
    {
        character->Rotation.y = 0.0f;
        FiniteStateMachine->SetState(PlayerFSM::WALK);
    }
    else if (IsKeyDown(KEY_D))
    {
        character->Rotation.y = -90.0f;
        FiniteStateMachine->SetState(PlayerFSM::WALK);
    }
    else if (IsKeyDown(KEY_S))
    {
        character->Rotation.y = 180.0f;
        FiniteStateMachine->SetState(PlayerFSM::WALK);
    }
}
```

The Demo9 project includes the complete source code for reference. You can compile and run the demo to explore the full implementation.

Now, you have a solid understanding of the core concepts of an FSM, demonstrated through the player character animation control example. It's important to note that the FSM method is not limited to player animation systems; it can also be applied to a variety of AI behavior simulations. These include enemy AI, game mechanics, dialog systems, game state management, and flow control, among others. FSMs are a versatile option to consider whenever you need to design a new AI control system, offering a clear and structured approach to managing state transitions.

After learning how FSMs are used to control character animations, we can now move on to exploring Behavior Trees, which offer a more flexible and scalable solution for handling complex decision-making processes in game AI.

## Using a Behavior Tree to make decisions

In the previous section, we introduced an FSM to control the player’s character animation, where decisions on movement and attack were made by the player. But how does an NPC make decisions? In this section, we will explore Behavior Trees, a powerful tool for handling NPC AI decision-making.

A Behavior Tree (BT) is a hierarchical structure decision-making model used primarily in AI systems. The basic structure consists of nodes that can be of different types: composite (e.g., selectors and sequences), decorators, and leaf nodes (e.g., tasks and conditions). These nodes are organized in a tree-like structure, where each node represents a specific action or condition in the decision-making process.

Here is a breakdown of the key components that make up a BT:

- Action nodes perform tasks such as moving, attacking, or interacting with objects.
- Condition nodes check whether certain conditions are met, such as whether an NPC can see the player or an object is within range.
- Composite nodes control the flow of the tree by managing the execution of child nodes. The most common types of composite nodes are Sequence and Selector.
- A Sequence node runs its child nodes in order, one after another, and only succeeds if all child nodes succeed. If any child node fails, the entire sequence fails.
- A Selector node runs its child nodes in order but succeeds as soon as one of the child nodes succeeds.
