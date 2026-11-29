![](bbox=[0.126, 0.089, 0.869, 0.403])

# Figure 12.17: MoveTo and Wait Tasks

This Sequence will fire off child tasks one by one until one fails, then the tree will start over. The AI Character will move to PatrolPoint1 , wait for 1.5 seconds (plus or minus 1.0 second, thanks to the random deviation), then move to PatrolPoint2 , and so on, until it reaches PatrolPoint4 . Notice the last Wait node. Without this, the AI Character would reach PatrolPoint4 and immediately run back to PatrolPoint1 without waiting.

Now we need a way to set the Patrol Points. Let’s add four FVector variables to the Enemy class.

+   6. In Enemy.h , just under the declaration for BehaviorTree , add:

```
UPROPERTY(EditAnywhere, Category = "BehaviorTree", Meta = (MakeEditWidget = true))
FVector PatrolPoint1;
```

```
UPROPERTY(EditAnywhere, Category = "BehaviorTree", Meta = (MakeEditWidget = true))
FVector PatrolPoint2;
```

```
UPROPERTY(EditAnywhere, Category = "BehaviorTree", Meta = (MakeEditWidget = true))
```