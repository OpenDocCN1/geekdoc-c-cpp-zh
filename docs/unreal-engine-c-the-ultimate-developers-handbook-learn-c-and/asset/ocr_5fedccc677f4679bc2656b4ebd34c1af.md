```
DECLARE_DYNAMIC_DELEGATE
|> DECLARE_DYNAMIC_DELEGATE
|> DECLARE_DYNAMIC_DELEGATE_EightParams
|> DECLARE_DYNAMIC_DELEGATE_FiveParams
|> DECLARE_DYNAMIC_DELEGATE_FourParams
|> DECLARE_DYNAMIC_DELEGATE_NineParams
|> DECLARE_DYNAMIC_DELEGATE_OneParam
|> DECLARE_DYNAMIC_DELEGATE_RetVal
|> DECLARE_DYNAMIC_DELEGATE_RetVal_EightParams
|> DECLARE_DYNAMIC_DELEGATE_RetVal_FiveParams
```

# Figure 11.3: The Different Dynamic Delegate Macros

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