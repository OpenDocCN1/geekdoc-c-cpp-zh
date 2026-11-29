Logging functionality is useful for developers. It can be used to show if and when certain functions are called, as well as print values as we have done here.

You may have noticed in the FirstActor constructor the line:

```
PrimaryActorTick.bCanEverTick = true;
```

This is a boolean that will enable or disable ticking functionality for the Actor depending on the value of it. Actor s are set to allow ticking functionality by default; you can set this value to false to disable ticking for this particular Actor .

Another useful function is BeginPlay . We will explore it now.

# BeginPlay

BeginPlay is an important function in Unreal Engine game programming. It is called at the start of an Actor 's lifetime. This means the start of the game for Actor s that are already in the level. For Actor s that are spawned (created in the world) dynamically, BeginPlay is called upon the creation of those Actor s.

Since we are spamming the log from Tick , we will want to comment out the UE_LOG macro there with two slashes, // . In BeginPlay , just under the Super call, we will place a new log:

```
UE_LOG(LogTemp, Warning, TEXT("Actor: %s was created!"), *GetName());
```

This time, we use the escape sequence %s which is used for strings. We call the function GetName , which is inherited from Actor (which inherits it from Object , and so on). The function GetName returns an FString , which is a type in Unreal Engine like the string class from the C++ Standard Library. This object type is itself not a string literal (a series of character values) but the string literal can be accessed by prefixing the FString value with an asterisk ( * ). This is an operator overload that exists for the FString class, which returns the string literal value from the FString object.

GetName gets the name of the Actor on which we are calling it. When we print this value to the Output Log for our FirstActor Actor ,