```
float rechargeTime;
};
```

Each time an attack is issued, the system randomly generates a cooldown time, assigns it to attackCooldown, and resets rechargeTime to zero. During each Update() call, we accumulate rechargeTime with the elapsed time since the last Update() was called. Once rechargeTime is equal to or greater than attackCooldown:

+   - For PlayerEntity, we will check if the player presses the space bar to issue an attack.
+   - For EnemyEntity, the entity will automatically attack the player once the cooldown period is over.

The following code snippet implements the Update() function of the PlayerEntity and EnemyEntity classes:

```
void PlayerEntity::Update(float elapsedTime){
    if (rechargeTime >= attackCooldown) {
        if (IsKeyPressed(KEY_SPACE) && _target != NULL && _target->HP > 0)
            DoAttack();
    } else {//still in cool down period
        rechargeTime += elapsedTime;
    }
    _super::Update(elapsedTime);
}

void EnemyEntity::Update(float elapsedTime){
    //Still in gameplay?
    if (Demo2F::gameOver == InProgress) {
        //Check if enemy can attack
        if (rechargeTime >= attackCooldown) {
            if (_target != NULL && _target->HP > 0) DoAttack();
        } else {
            rechargeTime += elapsedTime;
        }
    }
    _super::Update(elapsedTime); //process entity updates
}
```

If you try playing the demo, you'll find that it's very difficult to defeat the enemy. This is because our AI opponent is too perfect—it always attacks immediately after the cooldown period ends,