
CountessAttack Animation Montage, and in the Notifies section under the Viewport, notice this ribbon:

![](img/a1b5599f48baeb859393ce93e4e978a5_339_0.png)

# Figure 9.21: The Notifies Ribbon

Right-click in this ribbon and select Add Notify -> New Notify and name this notify AttackEnd. Make sure the notify is placed near the end of the ribbon, as shown in the following figure:

![](img/a1b5599f48baeb859393ce93e4e978a5_339_1.png)

# Figure 9.22: Adding the AttackEnd Notify

Now we will use this notify in the Animation Blueprint's Event Graph. Go there now. Right-click and type “attack end” and create an AnimNotify_AttackEnd node.

![](img/a1b5599f48baeb859393ce93e4e978a5_339_2.png)

# Figure 9.23: AnimNotify_AttackEnd Node

Using this event, we can access the Main variable, which stores a reference to the Character, and we can set the bAttacking variable since we made it BlueprintReadWrite. Remember, a Boolean exposed to Blueprints will not have the b on the front. Add the following functionality to the Animation Blueprint's Event Graph:

![](img/a1b5599f48baeb859393ce93e4e978a5_339_3.png)

# Figure 9.24: Changing the bAttacking Variable to False

Now when the attack animation finishes, this Anim Notify will trigger the `AnimNotify_AttackEnd` event and we will set the `bAttacking` variable to false. Once it is false, the `LMBDown` function will not exit early and will call the `Montage_Play` function, causing the Character to attack.

Test this out by pressing **Play** and spamming the left mouse button. Notice the Character only attacks once the previous attack has finished, as we desired.

Next, we are ready to create some more gameplay mechanics! Health pickups and hazards are common gameplay mechanics and are relatively easy to make. We will do so now.

## Health Pickups and Hazards

The basic form of a pickup is an object that hovers in the air waiting for the Character to walk over it. As soon as the Character does so, it disappears, often with a sound or special effect and the Character gains some form of benefit such as a health boost. We will create a basic Pickup class based on the `Actor` class, and this class will contain functionality necessary for Overlap Events.

## Creating the Pickup Class

We will now create the Pickup class.

- 1. In the **Content Browser**, in `C++ Classes -> FirstGame`, create a new C++ class based on `Actor`. Call this class `Item`.

- 2. In `Item.h`, just under `Item();`, add:

```
/** Overlapping sphere */
UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category = "Item | Collision")
class USphereComponent* CollisionVolume;

/** Base Mesh Component */
UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category = "Item | Mesh")
class UStaticMeshComponent* Mesh;
```

/** Toggles on/off rotating */
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category =
"Item | ItemProperties")
bool bRotate;

/** Rate at which the mesh should rotate */
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category =
"Item | ItemProperties")
float RotationRate;

We are forward declaring a USphereComponent for the overlap volume for our pickup. This will be the sphere that will trigger the pickup functionality when the Character overlaps with it. We placed it in a category called Item with a subcategory of Collision, so there will be a dropdown in the Details panel in the Item section called Collision where this item will be placed. We forward declared UStaticMeshComponent for the actual mesh of the item and we placed it in the Item category in its own subcategory Mesh. We then declare a bool bRotate to toggle rotating and a float RotationRate for the rate at which our item will rotate in the air.

- 3. Next, we will set these variables up in the constructor. Just under PrimaryActorTick.bCanEverTick = true;, add:

```
CollisionVolume =
CreateDefaultSubobject<USphereComponent>
(TEXT("CollisionVolume"));
RootComponent = CollisionVolume;
Mesh = CreateDefaultSubobject<UStaticMeshComponent>
(TEXT("Mesh"));
Mesh->SetupAttachment(GetRootComponent());
bRotate = false;
RotationRate = 45.f;
```

- 4. And we must add includes at the top of the file for the SphereComponent and the StaticMeshComponent :

```
#include "Components/SphereComponent.h"
```

```
#include "Components/StaticMeshComponent.h"
```

Now we can declare a function for overlapping the Sphere Component.

- 5. Add the following to Item.h just under the declaration of the Tick function:

```
UFUNCTION()
virtual void OnOverlapBegin(UPrimitiveComponent*
OverlappedComponent, AActor* OtherActor, UPrimitiveComponent*
OtherComp, int32 OtherBodyIndex, bool bFromSweep, const
FHitResult & SweepResult);
```

Now we can define it in Item.cpp, just under the Tick function body:

```
void Item::OnOverlapBegin(UPrimitiveComponent*
OverlappedComponent, AActor* OtherActor, UPrimitiveComponent*
OtherComp, int32 OtherBodyIndex, bool bFromSweep, const
FHitResult & SweepResult)
{
    UE_LOG(LogTemp, Warning, TEXT("OnOverlapBegin"));
}
```

We have placed a UE_LOG so that we can see proof of the function being called in the Output Log. Now we must bind this function to a Delegate for the Sphere Component.

- 6. Add the following in the BeginPlay function, just under Super::BeginPlay(); :

```
CollisionVolume->
OnComponentBeginOverlap.AddDynamic(this,
&Item::OnOverlapBegin);
```

Now when the Character overlaps with the sphere, OnOverlapBegin will be called and we should see a message in the Output Log.

Now we wish to make the mesh rotate at the rate of RotationRate .

- 7. Add the following to the Tick function, just under Super::Tick(DeltaTime); :

```
if (bRotate)
{
    FRotator Rotation = GetActorRotation();
    Rotation.Yaw += DeltaTime * RotationRate;
    SetActorRotation(Rotation);
}
```

Now if bRotate is true, we get the current rotation of the Actor and store it in a local variable, Rotation . We then simply add to its Yaw component the value DeltaTime * RotationRate which will result in the rotation's yaw increasing by a constant rate of RotationRate per second. Compile this code and maneuver back to the Unreal Engine editor.

# Creating the Item Blueprint

In the Content Browser , in C++ Classes -> FirstGame , right-click on Item and create a Blueprint based on it called BaseItem . Place this Blueprint in the Chapter9 folder.

You will only see the Sphere Component in the Viewport , as seen in the following figure:

![](img/a1b5599f48baeb859393ce93e4e978a5_343_0.png)

# Figure 9.25: The Sphere Component

Select Mesh from the Components panel and click the dropdown on the Static Mesh property. Select Shape_TriPyramid :

![](img/a1b5599f48baeb859393ce93e4e978a5_343_1.png)

# Figure 9.26: Selecting Shape_TriPyramid for the Static Mesh

Now we will scale it down a bit. In the Transform section in the Details panel, set the x, y, and z components of the scale each to 0.25:

![](img/a1b5599f48baeb859393ce93e4e978a5_344_0.png)

# Figure 9.27: Scaling the Pyramid Shape down

Now before we place one of these BaseItem in the world, select BaseItem(self) in the Components panel. Now, in the Details panel, notice the following section:

![](img/a1b5599f48baeb859393ce93e4e978a5_344_1.png)

# Figure 9.28: The Item Category

This exists because of the subcategories we gave to our variables in the UPROPERTY macros. Properties can be edited for the respective variables here, and in particular, let's take a look at the ItemProperties subcategory. Click its dropdown:

![](img/a1b5599f48baeb859393ce93e4e978a5_344_2.png)

# Figure 9.29: The ItemProperties Subcategory

We can change the values of Rotate and RotationRate because they were exposed to Blueprints using EditAnywhere . Check the Rotate checkbox.

Drag a BaseItem into the world and press Play . Notice that the pyramid rotates and with the Output Log open, we get the log message when the Character overlaps with it.
