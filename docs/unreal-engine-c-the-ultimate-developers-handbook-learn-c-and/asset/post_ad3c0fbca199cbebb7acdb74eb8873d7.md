
used ARotatingActor::StaticClass for it. This gives us a variable for the class we would like to get all Actors of.

- The third argument is an array of type TArray<AActor*> which will be filled in by the function. We created one of these called ActorsOfClass as a local variable.

After calling GetAllActorsOfClass , our ActorsOfClass array should contain pointers to all Actors in the world of the class type we specified. These are stored in the form of pointers to the AActor type. We then loop through all elements in ActorsOfClass , casting each one to the ARotatingActor type. We do this because we wish to access the ToggleRotate function, which is defined in the ARotatingActor class, not AActor . We check to see if the cast is successful, and if so, we call ToggleRotate on that object.

Compile this code, and in the Unreal Engine editor, open the MainCharacter_BP Blueprint. Add the following nodes to the Event Graph:

![](img/a1b5599f48baeb859393ce93e4e978a5_428_0.png)

Figure 11.2: Calling ToggleAllRotators from Blueprints

This way, we can simply use the R key to call this function, which we made BlueprintCallable in C++. Now press Play and notice that the RotatingActor_BP in the world starts and stops rotating with the press of the R key. In fact, you can duplicate the RotatingActors_BP instance as many times as you like, and you will find that pressing R toggles the rotation of all of them, thanks to our use of GetAllActorsOfClass .

Direct Class Communication is useful and simple. However, functions like GetAllActorsOfClass can be inefficient, especially if there are hundreds or thousands of Actors of the class you are getting. There are more efficient ways to achieve class-to-class communication. Delegates are one such technique. We will dive into them now.

## Communicating with Delegates

Delegates in Unreal Engine allow for one class to communicate with one or more other classes. The sender object will have a Delegate declared in its class, and the receiver will bind a function to that Delegate. There are three main categories of Delegates in Unreal Engine:

- Delegates : This is the basic form of Delegate. The sender class has the Delegate, and a receiver class binds a function to that Delegate that will be called in response to the sender triggering the Delegate.
- Dynamic Delegates : These Delegates can have functions bound to them from within Blueprints. They can be triggered from the sender class in C++, and other classes can bind functions to them both in C++ and in Blueprints.
- Multicast Delegates : These can have functions bound to them from multiple classes. A single sender can trigger the Delegate, resulting in multiple classes responding by calling their respective functions bound to the Delegate.

We will begin by creating a Delegate of the most basic category.

## Binding Functions to Delegates

Instead of getting all Actors of a particular class and casting them to a specific Actor (as we did with the ARotatingActor class), we will now take advantage of Delegates. In MainCharacter.h , let's create a Delegate. Add the following code, just under the list of #include s, but just above UCLASS() :

```
DECLARE_DELEGATE(FRotateDelegate);
```

This macro declares the identifier FRotateDelegate to be a Delegate type. But we must actually create a variable of this type to have the Delegate on the MainCharacter class. Just under the declaration for SetMaxHealth (in a public section), add:

```
FRotateDelegate RotateDelegate;
```

Now a Delegate called RotateDelegate exists for this class. We must have a function in our RotatingActor class, which we would like to bind to this Delegate. We already have ToggleRotate, so we'll use that. In RotatingActor.cpp, in BeginPlay , add the following:

```
APawn* Pawn = UGameplayStatics::GetPlayerPawn(this, 0);
AMainCharacter* MainCharacter = Cast<AMainCharacter>
(Pawn);
if (MainCharacter)
{
    MainCharacter->RotateDelegate.BindUObject(this,
    &ARotatingActor::ToggleRotate);
}
```

We use UGameplayStatics::GetPlayerPawn , passing in this for the World Context Object, and 0 for the player index. We then cast this value to AMainCharacter and store it in the local variable MainCharacter . After checking to see if this variable is valid, we then do the binding. We access the Character's RotateDelegate and call BindUObject , which binds a UFunction-based function to a Delegate. Since the function belongs to a UObject (AActor inherits from UObject), this is the appropriate function for binding this Delegate. BindUObject takes a User Object (which is the object doing the binding, so we pass in this ), followed by the address of the function we would like to bind. We pass in the address of ARotatingActor::ToggleRotate , using the address-of operator ( & ). Notice the function name must be fully qualified with the ARotatingActor:: prefix. In order for the above code to work, we must include the following at the top of RotatingActor.cpp :

```
#include "Kismet/GameplayStatics.h"
```

```
#include "MainCharacter.h"
```

We have created the Delegate and bound a function to it. Now we must actually trigger, or execute, the Delegate. In MainCharacter.cpp , in ToggleAllRotators , comment out the code we placed in there, and add the following:

```
RotateDelegate.ExecuteIfBound();
```

ExecuteIfBound will only execute the Delegate if a function is bound to it. There exists an Execute function, which performs no such check, so this one is safer. Now when we call ToggleAllRotators , this Delegate will simply execute and all functions bound to it will be called. Compile this code and in the Unreal Engine editor, press Play and use the R key to toggle the rotation of the rotating Actors.

This is the basic form of the Unreal Engine Delegate. Notice, however, that if you duplicate the Rotating Actor in the world, pressing the R key will only result in one of them toggling their rotation. This is because only one function can be bound to the basic Delegate. We will learn shortly how to bind multiple functions to the same Delegate. First, we will learn about the Dynamic Delegate.

## Binding Functions with Dynamic Delegates

Dynamic Delegates are similar to regular Delegates. They are slightly slower than regular Delegates, they can be serialized – meaning they can be translated into a format that can be stored and transmitted and reconstructed later. Their functions can be found by name. At the top of MainCharacter.h , add the following:

```
DECLARE_DYNAMIC_DELEGATE_RetVal_OneParam(float, FDynamicRotateDelegate, float, RotationSpeed);
```

This macro declares a Dynamic Delegate type, which we choose to call FDynamicRotateDelegate . Notice the _OneParam part. When typing this Delegate, IntelliSense should reveal to you the other options for the Dynamic Delegate creation macros:

```
DECLARE_DYNAMIC_DELEGATE
DECLARE_DYNAMIC_DELEGATE_EightParams
DECLARE_DYNAMIC_DELEGATE_FiveParams
DECLARE_DYNAMIC_DELEGATE_FourParams
DECLARE_DYNAMIC_DELEGATE_NineParams
DECLARE_DYNAMIC_DELEGATE_OneParam
DECLARE_DYNAMIC_DELEGATE_RetVal
DECLARE_DYNAMIC_DELEGATE_RetVal_EightParams
DECLARE_DYNAMIC_DELEGATE_RetVal_FiveParams
```

Figure 11.3: The Different Dynamic Delegate Macros

And the _RetVal part indicates that this Delegate is capable of binding a function with a return value. Notice also the Delegates with Param in the name. These are for creating Delegates which are capable allowing functions to be bound to them which have input parameters. For the macro DECLARE_DYNAMIC_DELEGATE_RetVal_OneParam , functions can be bound to this type of Delegate which return a value and have a single input parameter. For this macro, we have four arguments. First is the return type for the function that will be bound to this Delegate. Next is the name given to this Delegate. The second is the type of the parameter for functions that will bind to this Delegate, and the third is the name for this parameter.

In MainCharacter.cpp , just under the declaration for FRotateDelegate , add:

```
FDynamicRotateDelegate DynamicRotateDelegate;
```

Now, we will create a function to bind to this Delegate. In RotatingActor.h , declare:

```
UFUNCTION()
float SetRotationRate(float Rate);
```

And in RotatingActor.cpp , define:

```
float ARotatingActor::SetRotationRate(float Rate)
{
    float Temp = RotationRate;
    RotationRate = Rate;
    return Temp;
}
```
