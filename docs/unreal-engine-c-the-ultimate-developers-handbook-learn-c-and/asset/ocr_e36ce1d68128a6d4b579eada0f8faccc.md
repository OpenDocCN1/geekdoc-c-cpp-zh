We have created a TArray of pointers to the AActor class. We made this EditAnywhere so we can add elements to it from the Details panel. We made it BlueprintReadOnly in case we would like to access it from Blueprints, but we don't want it settable from Blueprints. We declared a Blueprint Callable function ActivateSwitchTargets which we would like to use to loop through the array of SwitchTarget s.

+   14. Define it in `FloorSwitch.cpp` as follows:

```
void AFloorSwitch::ActivateSwitchTargets()
{
    for (ASwitchTarget* SwitchTarget : SwitchTargets)
    {
        ISwitchInterface* Interface = Cast<ISwitchInterface>
        (SwitchTarget);
        if (Interface)
        {
            SwitchTarget->Activate_Implementation();
        }
    }
}
```

We loop through each item in SwitchTargets . Then we create a local variable of type ISwitchInterface* and populate it with the results from a cast to this type. If successful, we then use the SwitchTarget to call the Activate_Implementation function. It is important that we call the Interface function from the SwitchTarget variable and not the Interface variable, because from the Interface object, the function is not defined. This will result in the Activate_Implementation function being called, which is a Blueprint Native Event. The function will be called, in which we made a call to ActivateSwitchTarget(), a Blueprint Implementable Event which results in the starting of the Timeline in Blueprints.

+   15. Make sure the following are included in `FloorSwitch.cpp` :

```
#include "SwitchInterface.h"
#include "SwitchTarget.h"
```