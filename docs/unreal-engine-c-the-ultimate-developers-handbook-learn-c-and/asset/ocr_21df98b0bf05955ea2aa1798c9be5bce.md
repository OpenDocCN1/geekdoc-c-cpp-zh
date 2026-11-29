}
Notice we commented out the UE_LOG in ShiftKey . This is because ShiftKey , which will correspond to an axis mapping, will be called each frame, spamming the output log. This will make it difficult to see the messages logged by the E_KeyPressed and E_KeyReleased functions. We'll first test those functions. Then we'll uncomment the log in ShiftKey and test that one out.

Now that we have functions that we can bind to our action and axis mappings, let's do the actual mapping. Add the following code to SetupPlayerInputComponent , just under the call to Super::SetupPlayerInputComponent :

```
// Set up gameplay key bindings
check(PlayerInputComponent);
// Action Mappings
PlayerInputComponent->BindAction("E_Key", IE_Pressed, this, &AFirstPawn::E_KeyPressed);
PlayerInputComponent->BindAction("E_Key", IE_Released, this, &AFirstPawn::E_KeyReleased);
// Axis Mappings
PlayerInputComponent->BindAxis("SHIFT_Key", this, &AFirstPawn::ShiftKey);
```

Notice that as soon as we access a function on PlayerInputComponent we are met with a red underline indicating an error. Hovering over this underlined identifier, we can see an error that says "pointer to incomplete class type is not allowed." This is because Intellisense will not recognize this class type until we add the proper include. Add this to the includes at the top of FirstPawn.cpp :

```
#include "Components/InputComponent.h"
```

Now let's take a look at the code we added to SetupPlayerInputComponent .

# The check Assertion