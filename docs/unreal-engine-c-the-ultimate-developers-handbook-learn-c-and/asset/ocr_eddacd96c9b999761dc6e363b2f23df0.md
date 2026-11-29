```
EnemyController->GetBlackboard()->
>SetValueAsVector(TEXT("PatrolPoint4"), PatrolPoint4 + Location);
```

+   8. And add the following includes:
+   #include "EnemyController.h"
+   #include "BehaviorTree/BlackboardComponent.h"

First we get the location of the AI Character and store it in the local variable Location . We also call GetController which returns the Controller in the form of an AController* . In order to access the function GetBlackboard which we declared in the AEnemyController class, we must cast to AEnemyController . Next, we call GetBlackboard to get our BlackboardComponent . We use the function SetValueAsVector on the BlackboardComponent to set the value for the Blackboard Key. This function requires the name of the Blackboard Key in the form of an FName . We can simply provide the name as a string wrapped in a TEXT macro and it will be converted to an FName for us. The next parameter is the value to set the Blackboard Key to. Since the key is a Vector , we must provide an FVector . We use the value of PatrolPoint1 with the AI Character's location added, since PatrolPoint1 will be a value local to the AI Character (because we made it an editable widget). We do the same for PatrolPoint2 , PatrolPoint3 , and PatrolPoint4 . The result is that the Blackboard Key values for the four Patrol Points will be set to these values.

+   9. Now return to the Unreal Engine editor and drag our FVector 3D Widgets to our desired patrol locations.

![](bbox=[0.23, 0.7, 0.77, 0.87])

# Figure 12.18: The Patrol Point Vector Widgets