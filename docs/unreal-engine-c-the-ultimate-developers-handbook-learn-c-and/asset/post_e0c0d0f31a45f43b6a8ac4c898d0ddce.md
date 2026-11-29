
static ConstructorHelpers::FClassFinder<APawn>
PlayerPawnBPClass(TEXT("Class'/Script/FirstGame.FirstPawn"));
if (PlayerPawnBPClass.Class != NULL)
{
    DefaultPawnClass = PlayerPawnBPClass.Class;
}

Now compile and maneuver back to the Level Editor. Click on the Output Log panel to make sure you can see the Output Log. Then press Play. Click in the Viewport and press and release the E key. You should see the messages “E Key Pressed” and “E Key Released” printed to the Output Log.

Next, go back to FirstPawn.cpp and uncomment the UE_LOG call in the ShiftKey function. Compile and go back to the Level Editor, press Play, and search in the World Outliner for FirstPawn. Notice that a FirstPawn object has been spawned. Now, with the Output Log visible, click in the Viewport and press the left SHIFT key. Notice the warning message being spammed to the log showing a value of 2.0 corresponding to the axis value, scaled by 2.0 since we changed the Scale value next to the Left Shift mapping in Project Settings. Next, press the Right SHIFT key and notice the value of 1.0 in the message that is spamming the log. Thus we now see that, even though the two SHIFT keys are mapped to the same axis mapping, they send different values to the ShiftKey function.

We now understand that the GameMode class determines which Pawn is spawned in the world, and we have seen that even if we delete the Pawn from the level, an object of the class designated by the Default Pawn is spawned. We saw that if a Default Pawn is not set, the DefaultPawn class is used, which contains the ability to look around and fly throughout the level. We saw that we can create a variable for a Blueprint or class within the Content Browser by using the ConstructorHelpers static library and instantiating an object of the FObjectFinder struct, supplying a file path to the class in the Content Browser. We saw that using the Class member of this struct gives us the value which we can set on the DefaultPawnClass variable, which is inherited from the AGameModeBase class, from which FirstGameGameMode derives.

We noticed in **Project Settings** that there are a few axis and action mappings already set up for this game project, since this project is based on the Third Person project template. This is why the ThirdPersonCharacter Pawn is capable of movement. We will now use some of these action and axis mappings to map functionality to our Pawn class.

## Binding Functions to Action and Axis Mappings

We will now add functionality for moving the Pawn. Before we do this, let's create a Blueprint based on our C++ class FirstPawn and learn how we can set the Default Pawn class from within the **Level Editor**.

## Creating a Blueprint Based on the FirstPawn Class

First, comment out the code in the FirstGameGameMode constructor in FirstGameGameMode.cpp :

```
/*
static ConstructorHelpers::FClassFinder<APawn>
PlayerPawnBPClass(TEXT("Class'/Script/FirstGame.FirstPawn"));
if (PlayerPawnBPClass.Class != NULL)
{
DefaultPawnClass = PlayerPawnBPClass.Class;
}
*/
```

Compile the code. Next, we will create Blueprints based on FirstPawn and FirstGameGameMode.

- 1. In the **Content Browser**, maneuver to **C++ Classes -> FirstGame**. Right-click on FirstPawn and select Create Blueprint class based on FirstPawn. Select the folder Chapter6 and name the Blueprint FirstPawn_BP.
- 2. The FirstPawn_BP Blueprint Editor will open. Click the tab at the top and dock it to the top of the Level Editor.
- 3. In C++ Classes -> FirstGame, right-click on FirstGameGameMode and select Create Blueprint Based on FirstGameGameMode. Select the folder Chapter6 and name the Blueprint FirstGM_BP.
- 4. In the Details panel in FirstGM_BP, under the Classes section, notice the Default Pawn Class item. Click on the dropdown and select FirstPawn_BP. Compile, Save, and close this Blueprint.
- 5. Back in Project Settings -> Input, for Default Game Mode, click the dropdown and select FirstGM_BP.
- 6. Maneuver back to the Level Editor. From the Modes panel, find a Player Start and drag one into the level.

Now press Play. In the World Outliner, search for “pawn” and notice that now we have FirstPawn_BP in the world. Notice also that the Pawn was spawned at the location of the Player Start. With the Output Log open, click in the Viewport and test out the E key, the Left SHIFT key, and the Right SHIFT key. The log messages should be functional.

Before we add code to move our Pawn, it would be nice to have a visual representation for it, such as a mesh. We would also like to have a camera, which we can add as a component to our Pawn class.

## Adding Components to the FirstPawn Class

We first must declare the variables for the mesh, camera, and a Spring Arm Component.

### Declaring the Variables for Components in FirstPawn

Add the following code to FirstPawn.h, just below the GENERATED_BODY() macro, just above the public section (this is a private section, as the body of a class is private by default).

```
/** Mesh component to give the Pawn a visual representation in the world */
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = Camera, meta = (AllowPrivateAccess = "true"))
class UStaticMeshComponent* MeshComponent;
```

```
/** Camera boom positioning the camera behind the Pawn */
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = Camera, meta = (AllowPrivateAccess = "true"))
class USpringArmComponent* CameraBoom;
```

```
/** Follow camera */
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = Camera, meta = (AllowPrivateAccess = "true"))
class UCameraComponent* FollowCamera;
```

The first item is a forward declaration for a pointer to the class type UStaticMeshComponent, called MeshComponent. The UPROPERTY macro is marked with VisibleAnywhere, allowing us to see this item in the Details panel for the Blueprint as well as in the Details panel for instances in the level, but we cannot edit it. BlueprintReadOnly makes this item accessible in the Event Graph (via a Get node), but not changeable (via a Set node). We have also used a new keyword: meta. The syntax looks a bit weird, but adding: meta = (AllowPrivateAccess = "true") to the UPROPERTY macro results in a form of access modification in Blueprints. The AllowPrivateAccess property, when set to true, results in this property being exposed to Blueprint, but only to graphs internal to this class.

The next two variable declarations are for a USpringArmComponent and a UCameraComponent, respectively. A spring arm is a type of object that allows us to have something to which we can attach our camera, like a camera boom, hence the name, CameraBoom. The camera is what will allow us to have our view in the Viewport focus on the Pawn in the game, like the camera on the ThirdPersonCharacter did.

We now need to instantiate these items in the `FirstPawn.cpp` file.

### Instantiating Objects for the Components

In the constructor, just under the PrimaryActorTick.bCanEverTick = true; line, add:

```
MeshComponent =
CreateDefaultSubobject<UStaticMeshComponent>
(TEXT("MeshComponent"));
SetRootComponent(Cast<USceneComponent>
(MeshComponent));
```

```
CameraBoom =
CreateDefaultSubobject<USpringArmComponent>
(TEXT("CameraBoom"));
CameraBoom->SetupAttachment(RootComponent);
```

```
FollowCamera =
CreateDefaultSubobject<UCameraComponent>
(TEXT("FollowCamera"));
FollowCamera->SetupAttachment(CameraBoom,
USpringArmComponent::SocketName);
```

The use of the function CreateDefaultSubobject results in creating an instance of each of the three components. The function SetRootComponent is used to designate MeshComponent to be the root. This will prevent the default Root Component from being generated automatically. Because the inherited variable RootComponent is of type USceneComponent, we must cast the MeshComponent variable to a USceneComponent. Because MeshComponent is of type UStaticMeshComponent, which derives from USceneComponent, the cast will be successful. This results in the Static Mesh Component MeshComponent being set as the Pawn's Root Component. This means that any transformations performed on MeshComponent, such as setting its location, rotation or scale in the world, will be applied to all the other components in the object.
