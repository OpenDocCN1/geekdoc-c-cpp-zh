
ActorsOfClass array, which is the first ARotatingActor object stored in it.

Once this function has been called, the object returned and stored in NavPath will contain path information. One item this variable contains is a list of points called PathPoints. We first check to make sure PathPoints contains elements in it, then we loop through it. Each element in PathPoints is an FVector for the location of that path point. Finally, to visualize these points, we use DrawDebugSphere to create a sphere at the location of each path point.

- 6. In MainCharacter.cpp, add the following includes:

```cpp
#include "NavigationSystem.h"
#include "NavigationPath.h"
```

This will enable us to use the UNavigationSystemV1 and UNavigationPath (the type for NavPath) types.

Now, compile this code and press Play. There should be red debug spheres starting at the Character's location and ending at the Rotating Actor. We will observe a key detail about the pathfinding algorithm used. First, drag the Rotating Actor to a spot in the world where there are no obstacles between it and the Character.

![](img/a1b5599f48baeb859393ce93e4e978a5_453_0.png)

### Figure 12.4: The Path Without Obstacles

You will notice that the path consist of relatively few points (in the case of the above figure, only two). This is because finding a path from one location to another without any obstacles is relatively simple and two points are sufficient to represent that path. Now, drag an object between the Character’s starting location and the location of the Rotating Actor.

![](img/a1b5599f48baeb859393ce93e4e978a5_454_0.png)

### Figure 12.5: Path with an Obstacle in the Way

You will now see that the path contains more points and that they form a path around the obstacle. This is what makes pathfinding algorithms so valuable. An AI-driven Character can chase after a target and appear smart enough to move around obstacles rather than simply attempt to move straight through them.

Now that we have a taste of what pathfinding algorithms can do for us, it’s time to learn how to create artificially intelligent Characters! We first must include the AI Module so that we have access to AI functions in Unreal Engine.

## Including the AI Module

In FirstGame.Build.cs, add “AIModule” to PublicDependencyModuleNames. It should look like the following:

```cpp
PublicDependencyModuleNames.AddRange(new string[] { "Core",
"CoreUObject", "Engine", "InputCore", "HeadMountedDisplay",
"UMG", "NavigationSystem", "AIModule" });
```

Now we will have AI functionality at our fingertips. Let's take a look at the different components that come together to make Unreal Engine's AI system work.

## The Different Components of Unreal Engine AI

Unreal Engine AI involves several different components. Together, these come together to create functional AI. Here we go over the different elements in an high-level overview.

- **AI Characters**: AI Characters are simply Characters derived from the Character class, just like our MainCharacter class. The difference for AI Characters is that they use the **AAIController** for their Controller class.
- **AI Controller**: The AIController class is similar to the Controller class in that is handles movement for the Character. However, AI Controllers have additional functionality designated for AI Characters, such as causing the Character to move to a target given a navigation path.
- **Behavior Trees**: A **Behavior Tree** is a special system of nodes that determines how an AI Character behaves. It is different than the Blueprint nodes we are used to adding to an **Event Graph**. The Behavior Tree consists of AI-specific nodes designed to control the AI Character.
- **Blackboard**: A Blackboard allows variables to be accessed by all of the elements in an AI system. Think of it like an actual chalk board where all the pertinent variables to the AI Character are listed and any element in the system can look at and potentially change the values of the variables on the board.
- Navigation Meshes: As we have seen previously, the Navigation Mesh determines where in the level the pathfinding algorithms can work. Outside of the area of a Navigation Mesh, AI does not function.

These elements come together to form the AI system in Unreal Engine. We will be bringing these features together to create functional AI. Next, we will dive deeper into the AIController class.

## The AI Character Class

We will need to create our own AI Character class in order to have an AI-controlled Character in our game. Create a new class based on Character and call it Enemy. Add the following just under the declaration for the constructor:

```cpp
UPROPERTY(EditAnywhere, Category = "Pawn")
class UBehaviorTree* BehaviorTree;
```

Now we have a variable for storing the Behavior Tree in the Enemy class. Compile your code.

Next, in the Unreal Engine editor, in the Content Browser, just under Content, create a new folder called Chapter12. Create a Blueprint based on Enemy called Enemy_BP and place it in this new folder. Double-click it to open it.

## Selecting a Mesh and Using the Countess AnimBP

The Countess Character came with several different versions of the Skeletal Mesh, each of which use the same skeleton asset. This means we can reuse the Animation Blueprint for the Enemy class. In the Components panel, select Mesh and in the Details panel, set Skeletal Mesh to SM_Countess_Carnivale. Rotate the mesh 90 degrees counterclockwise and bring it down in the Z direction by 80 units. Under the Animation section, set Animation Mode to Use Animation Blueprint and for Anim Class select MainAnim_BP.

![](img/a1b5599f48baeb859393ce93e4e978a5_457_0.png)

### Figure 12.6: Adding a Mesh for the Enemy

Next we will create our AI Controller for the Enemy Character.

## The AI Controller Class

The AIController is similar to the PlayerController class. It handles possessing the pawn it's meant to control. However, it contains additional functions designed for AI. For example, it has the ability to move to a particular location or Actor in the world. It also has a variable for storing a reference to the Blackboard. For these reasons, we will use an AIController.

## Creating an AIController

We will now create an AIController class.

- 1. Create a new class based on AIController. You will need to check Show All Classes in the top right of the Unreal Engine Class Creation Wizard.

![](img/a1b5599f48baeb859393ce93e4e978a5_458_0.png)

### Figure 12.7: Creating a Class Based on AIController

- 2. Name this class EnemyController.
- 3. Just under GENERATED_BODY() in EnemyController.h, add:

```cpp
public:
AEnemyController();
virtual void OnPossess(APawn* InPawn) override;
UBlackboardComponent* GetBlackboard();

protected:
UPROPERTY(BlueprintReadWrite, Category = Behavior)
class UBlackboardComponent* BlackboardComponent;
UPROPERTY(BlueprintReadWrite, Category = Behavior)
class UBehaviorTreeComponent* BehaviorTreeComponent;
```

We will be overriding the OnPossess function, which is called when the Controller possess the Pawn it is assigned to. We also are creating a protected section in which we declare two variables. The first is of type UBlackboardComponent* called BlackboardComponent, for storing the Blackboard Component called Enemy. The second is of type UBehaviorTreeComponent* called BehaviorTreeComponent for storing the Behavior Tree Component. We mark these both with UPROPERTY and make them both BlueprintReadWrite so we can access and set their values from within Blueprints. We also created a getter for BlackboardComponent in the public section so we can easily access it.

- 4. Now, in EnemyController.cpp in the constructor, add the following:

```cpp
BlackboardComponent =
CreateDefaultSubobject<UBlackboardComponent>
(TEXT("BlackboardComp"));
check(BlackboardComponent);
```

```cpp
BehaviorTreeComponent =
CreateDefaultSubobject<UBehaviorTreeComponent>
(TEXT("BehaviorTreeComp"));
check(BehaviorTreeComponent);
```

Here, we are using CreateDefaultSubobject to create a UBlackboardComponent and a UBehaviorTreeComponent. We also use the check macro to ensure these are valid and cause execution to halt if they are not valid.

- 5. Now, in EnemyController.cpp, provide the definition for the overridden function OnPossess:

```cpp
void AEnemyController::OnPossess(APawn* InPawn)
{
Super::OnPossess(InPawn);
if (InPawn == nullptr)
{
return;
}
AEnemy* Enemy = Cast<AEnemy>(InPawn);
if (Enemy)
