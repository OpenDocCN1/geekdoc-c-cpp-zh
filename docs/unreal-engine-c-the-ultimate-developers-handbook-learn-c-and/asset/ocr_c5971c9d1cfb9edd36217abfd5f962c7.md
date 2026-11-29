```
{
if (Enemy->BehaviorTree)
{
BlackboardComponent->InitializeBlackboard(*(Enemy->
>BehaviorTree->BlackboardAsset));

BehaviorTreeComponent->StartTree(*(Enemy->BehaviorTree));
}
}
}
```

+   6. And add these includes to the top of the file:

```
#include "Enemy.h"
#include "BehaviorTree/BlackboardComponent.h"
#include "BehaviorTree/BehaviorTree.h"
```

As soon as the Controller possesses its Pawn, we check the input parameter InPawn and cast it to an AEnemy . We store this in a local variable called Enemy , then check to see if the cast was successful. If so, we check to make sure Enemy->BehaviorTree is valid, then take BlackboardComponent and use InitializeBlackboard . This is how to assign a given Blackboard to this AI Controller. We access the BehaviorTree variable we added to the Enemy class and access its BlackboardAsset member variable. The Enemy 's BehaviorTree variable will be set later in Blueprints. Since BehaviorTree 's member BlackboardAsset is a pointer, we must dereference it using the dereference operator ( * ) because InitializeBlackboard takes an argument of type UBlackboardData , not a pointer.

Next, we start our BehaviorTreeComponent . This gets the Behavior Tree to begin executing its logic (we haven't added any yet, but we will). This is done by calling StartTree on it, which takes an argument of type UBehaviorTree . Again, this is not a pointer, so after we access the variable BehaviorTree from Enemy , which is a pointer, we must dereference it.

+   7. Let's also define the getter for BlackboardComponent :