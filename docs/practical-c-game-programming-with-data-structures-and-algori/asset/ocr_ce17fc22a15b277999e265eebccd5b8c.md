it returns BT_RUNNING to stop the tree evaluation. The implementation of the Update function is shown here:

```
ETreeStatus GuardTask::Update(float DeltaTime)
{
    auto modelComponent = _BT->GetBlackboard().NPC->GetComponent<ModelComponent>();
    FSM::ECharacterState animState = (FSM::ECharacterState)modelComponent->GetAnimation();
    if (_BT->GetBlackboard().DistanceFromPlayer <= 15.0f)
    {
        return BT_FAILURE;
    }
    else if (animState != EnemyFSM::ECharacterState::IDLE)
    {
        auto bt = _BT->GetBlackboard().FSM;
        bt->SetState(EnemyFSM::ECharacterState::IDLE);
    }
    return BT_RUNNING;
}
```

Then, the Update function of the GotoHeroTask class evaluates the distance between the player and the NPC. If the distance is less than or equal to 3 (the attack range), it returns BT_SUCCESS, allowing the BT to proceed to the next sibling node (the AttackTask node). Otherwise, it returns BT_RUNNING, halting further tree evaluation:

```
ETreeStatus GotoHeroTask::Update(float DeltaTime)
{
    auto blackboard = _BT->GetBlackboard();
    auto player = blackboard.Player;
    auto npc = blackboard.NPC;
    auto modelComponent = npc->GetComponent<ModelComponent>();
    FSM::ECharacterState animState = (FSM::ECharacterState)modelComponent->GetAnimation();
    auto fsm = blackboard.FSM;
    if (blackboard.DistanceFromPlayer <= 3.0f)
    {
        return BT_SUCCESS;
    }
}
```