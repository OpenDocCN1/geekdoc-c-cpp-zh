which is inherited from the AGameModeBase class, from which FirstGameGameMode derives.

We noticed in **Project Settings** that there are a few axis and action mappings already set up for this game project, since this project is based on the Third Person project template. This is why the ThirdPersonCharacter Pawn is capable of movement. We will now use some of these action and axis mappings to map functionality to our Pawn class.

# Binding Functions to Action and Axis Mappings

We will now add functionality for moving the Pawn. Before we do this, let's create a Blueprint based on our C++ class FirstPawn and learn how we can set the Default Pawn class from within the **Level Editor** .

# Creating a Blueprint Based on the FirstPawn Class

First, comment out the code in the FirstGameGameMode constructor in FirstGameGameMode.cpp :

```
/*
static ConstructorHelpers::FClassFinder<APawn>
PlayerPawnBPClass(TEXT("Class'/Script/FirstGame.FirstPawn""));
if (PlayerPawnBPClass.Class != NULL)
{
DefaultPawnClass = PlayerPawnBPClass.Class;
}
*/
```

Compile the code. Next, we will create Blueprints based on FirstPawn and FirstGameGameMode .

+   1. In the **Content Browser** , maneuver to **C++ Classes -> FirstGame** . Right-click on FirstPawn and select Create Blueprint class based on