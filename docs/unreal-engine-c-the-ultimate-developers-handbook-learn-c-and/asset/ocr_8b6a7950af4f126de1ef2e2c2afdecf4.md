When saving a game, we can specify a player name, as well as a slot. We will create two variables, one of the type FString for the player's name, and one of type uint32 for the player's slot. Add the following to CountessSaveGame.h , just under GENERATED_BODY() :

```
public:
UCountressSaveGame();

UPROPERTY(VisibleAnywhere, Category = Basic)
FString PlayerName;

UPROPERTY(VisibleAnywhere, Category = Basic)
uint32 UserSlot;

UPROPERTY(VisibleAnywhere, Category = Basic)
float Health;

UPROPERTY(VisibleAnywhere, Category = Basic)
float MaxHealth;

UPROPERTY(VisibleAnywhere, Category = Basic)
FVector WorldLocation;

UPROPERTY(VisibleAnywhere, Category = Basic)
FRotator WorldRotation;
```

We created a public section and declared the constructor so we can initialize our variables. We created PlayerName and UserSlot and made them VisibleAnywhere . Notice that we gave these variables the Category of Basic . This is not optional! We must give our variables the Category of Basic if we want them to be savable. We also created float variables for Health and MaxHealth so we can save them, as well as an FVector for the Character's world location and an FRotator for the Character's world rotation. In CountessSaveGame.cpp , we will define the constructor:

```
UCountressSaveGame::UCountressSaveGame()
{

    PlayerName = TEXT("Default");
```