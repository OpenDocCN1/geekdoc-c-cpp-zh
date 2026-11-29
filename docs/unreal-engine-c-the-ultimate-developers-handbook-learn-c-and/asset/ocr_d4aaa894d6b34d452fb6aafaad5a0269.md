# Setting the Default Pawn in the GameMode class

You will see a definition for the constructor of the FirstGameGameMode class, inside of which are the following lines of code:

```
// set default pawn class to our Blueprinted character
static ConstructorHelpers::FClassFinder<APawn>
PlayerPawnBPClass(TEXT("/Game/ThirdPersonCPP/Blueprints/ThirdPersonCharacter"));
if (PlayerPawnBPClass.Class != NULL)
{
    DefaultPawnClass = PlayerPawnBPClass.Class;
}
```

The code above results in setting the default Pawn class for this game mode. By creating a static variable of type ConstructorHelpers::FClassFinder<APawn> called PlayerPawnBPClass , we have instantiated an object that contains a member called Class . This member is of type TSubclassOf<APawn> . We will cover this type in more detail later in the book, but for now, it is enough to understand that this type is the equivalent of a C++ variable that points to a Blueprint or a class from the Content Browser . ConstructorHelpers is a static library (a class which contains static functions). Static functions do not require an instance of the class to which they belong to be instantiated. They can simply be called by fully qualifying the class name. FClassFinder is a template struct . When created, the template type parameter must be passed in; in our case, we pass in APawn . The struct object we create as a result, PlayerPawnBPClass , can be used to create a variable that corresponds to a particular Blueprint from the editor. The Blueprint is determined with the file path passed in when creating the variable PlayerPawnBPClass . Finally, the FirstGameGameMode class inherits a variable called DefaultPawnClass , which we can set equal to the Blueprint corresponding to the PlayerPawnBPClass variable. As long as the