# Handling damage and defeat

When an ApplyDamage event is received, we call the entity's DealDamage() function to calculate the actual damage. If the damage causes the entity's HP to drop to zero, the entity will add a new LostLife event to its own queue and process it the next time Update() is called.

The following code snippet implements the DealDamage() function:

```
void AliveEntity::DealDamage(int originalValue){
    int dmgVal = originalValue;
    HP -= dmgVal;
    //...
    if (HP < 0)
        AddAction(ActionID::LostLife, 0);
}
```

You might wonder why we don't handle the entity's defeat immediately within the same Update() call, instead of sending an event to itself and processing it in the next Update().

True, there is virtually no difference in this demo if you choose to do so. However, in real video games, it's common practice to minimize the tasks performed in a single Update() call to prevent performance issues. Overloading an Update() function with too many tasks can delay rendering the next frame.

Defeating an entity in a real game typically involves much more than this simple project illustrates—it might include setting up new animations, triggering visual effects, playing sound effects, and more. Therefore, it's good practice to do less in a single Update() call and spread the workload across multiple updates.

The eventQueue acts as a useful to-do list. Even if you don't process every ActionEvent in one Update() call, you can continue processing them in subsequent calls. If your event is processed in the next Update() call—typically within 1/30 of a second, depending on your frame rate—it's perceived as occurring instantaneously by players.

# Cooldown implementation

Now, let's explore another interesting feature: implementing the attack cooldown period. The Knight's Update() function includes an elapsedTime parameter, representing the time interval since the last call. We can use this feature to calculate the cooldown time. The first thing to do is to add the necessary variables:

```
class AliveEntity : public Entity { //...
    float attackCooldown;
```