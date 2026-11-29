

![](img/a1b5599f48baeb859393ce93e4e978a5_196_0.png)

### Figure 5.17: The Event Print Level Node

We can define the functionality for the Print Level function here in Blueprints.

- 6. Drag off of the output execution pin and release. Then type “print string” and select Print String.

![](img/a1b5599f48baeb859393ce93e4e978a5_196_1.png)

### Figure 5.18: Calling Print String from Print Level

- 7. Right-click in the Event Graph and type “get Actor level” and select Get Actor Level. You will now see an Actor Level node.

- 8. Drag the output pin from Actor Level into the input In String pin in the Print String node. A conversion from integer to String node will automatically appear, performing the conversion for you.

![](img/a1b5599f48baeb859393ce93e4e978a5_196_2.png)

### Figure 5.19: Implementing Event Print Actor Level

Now when Print Level gets called, the functionality defined in the Event Graph will be carried out. We simply need to call the function somewhere. We can call the function from the `Tick` event.

- 9. Drag off of the output execution pin on `Check Lifetime` and type “print level” and select `Print Level`.

![](img/a1b5599f48baeb859393ce93e4e978a5_197_0.png)

### Figure 5.20: Calling Print Level in Begin Play

Now the `Print Level` function will be called each frame, printing the current value of `Actor Level` to the screen.

Test these functions out by pressing `Play` and noticing the spamming of the `Viewport` with the result of the `Print String` function. Then select `FirstActor_BP` in the `World Outliner` and see the `Actor Level` variable updating in real-time, increasing by 1 each frame.

We will gain much more experience using these capabilities throughout this book. Now that we have a taste of them, we are ready to move on to the next feature of the `Actor` class: components.

## Components – Adding a Static Mesh

`Components` are objects that belong to other objects. An `Actor` often needs a visual representation in the world, and this is typically in the form of a mesh. Our project has several meshes already, thanks to the fact that we chose to include starter content when we created the project.

While we can easily add components from the `Blueprint Editor`, we may wish to create the component in C++ so we can have a variable that can give us access to the component in our game code. We will create a component of the type `StaticMeshComponent` and expose it to Blueprints.

- 1. Just under the `ActorLifetime` and `ActorLevel` variables, add:

```
UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category
= "Learning About Components")
class UStaticMeshComponent* FirstActorMesh;
```

We have created a pointer to StaticMeshComponent. While classes derived from the Actor type have names prefixed with an A, the StaticMeshComponent type name is prefixed with a U, indicating that it is based on the UObject class, and that it is not an Actor. You will also notice the use of the class keyword. This is known as a forward declaration – a way of telling the compiler that the header for the class in question is not included in this immediate file, but that it will be included somewhere down the line. This satisfies the compiler when it stumbles upon the UStaticMeshComponent class type in a file that does not contain the header which defines it. The compiler will, however, expect to see that header file if the variable of that particular type ends up getting used. We will use the variable in the .cpp file, thus we will need to include a header file there. By forward declaring it in the .h file, we skirt around the requirement to include its header file here, thus only needing to include it where it's really needed: the .cpp file. By keeping the amount of header file inclusion to a minimum, we can reduce code bloat (the tendency for code to be unnecessarily large).

So how do we know which header file we will need to include for the UStaticMeshComponent type? One way is to check the Unreal Engine official documentation. By searching for “UE4 UStaticMeshComponent” in your favorite search engine or by visiting the official Unreal Engine documentation page directly at https://docs.unrealengine.com you can search the documentation for the class type in question. Searching for UStaticMeshComponent will bring you to the documentation for the class, showing the inheritance hierarchy for it, as well as other information including the header file you must include to use the class.

### Inheritance Hierarchy

- UObjectBase
- UObjectBaseUtility
- UObject
- UActorComponent
- USceneComponent
- UPrimitiveComponent
- UMeshComponent
- UStaticMeshComponent
- UControlPointMeshComponent
- UGizmoHandleMeshComponent
- UInstancedStaticMeshComponent
- ULandscapeMeshProxyComponent
- UMaterialBillboardComponent
- UProceduralMeshComponent

### References

| Module | Engine |
|---|---|
| Header | /Engine/Source/Runtime/Engine/Classes/Components/StaticMeshComponent.h |
| Include | #include "Components/StaticMeshComponent.h" |

### Figure 5.21: The Documentation Page for UStaticMeshComponent

We will thus use the include given here in the .cpp file for FirstActor.

- 2. Add the following line to the FirstActor.cpp file, just under #include "FirstActor.h":

```
#include "Components/StaticMeshComponent.h"
```

Now when we use the type in the .cpp file, it will be defined and the compiler will be happy.

So, we now have a variable called FirstActorMesh, of type UStaticMeshComponent*, which is a pointer. But we haven't actually created an instance of this type. We simply have a pointer, which is an address to a memory location, but we need to actually create a StaticMeshComponent to fill that memory location. We learned in Chapter 4 – C++ Programming Basics that we can use the new keyword to dynamically create a new object, but then we would need to keep track of it and delete it with the delete keyword when we are finished with it. But in Unreal Engine, we have garbage collection, so we typically don't use the new keyword. So how do we construct our component?

It turns out that there is a special **Factory function** (a function that creates a new object and returns that object) designed to create new **subobjects** (components belonging to a given object) in the **constructor** of an object. This function is called CreateDefaultSubobject and it is a template function (refer to _Chapter 4 – C++ Programming Basics_ for more information on template functions).

- 3. We will create our new component by adding the following lines to the constructor, just below PrimaryActorTick.bCanEverTick = true;:

```
FirstActorMesh =
CreateDefaultSubobject<UStaticMeshComponent>
(TEXT("FirstActorMeshComp"));
SetRootComponent(FirstActorMesh);
```

The function CreateDefaultSubobject takes a template type parameter, for which we supply UStaticMeshComponent. The argument in the parentheses is a TEXT macro in which we supply a text label for our component (used internally in the labeling of this object). This function call results in the construction of an object of type UStaticMeshComponent and returns its address. We then are able to store that address in the pointer variable we created, called FirstActorMesh.

- 4. Now that we have created our new component, maneuver back into the **Blueprint Editor** for `FirstActor_BP` and see FirstActorMesh in our **Components** panel:

![](img/a1b5599f48baeb859393ce93e4e978a5_200_0.png)

### Figure 5.22: Our FirstActorMesh Component

- 5. Click on this component to select it. Once selected, the Details panel will now show the properties of the new Static Mesh Component.

![](img/a1b5599f48baeb859393ce93e4e978a5_201_0.png)

### Figure 5.23: Details Panel for the Static Mesh Component

Among these properties is a Static Mesh property. This can be populated with a Static Mesh from the dropdown menu.

- 6. Select Shape_QuadPyramid from the dropdown list. The mesh will appear in the Viewport in the Blueprint Editor.

![](img/a1b5599f48baeb859393ce93e4e978a5_201_1.png)

### Figure 5.24: Selecting a Pyramid for the Static Mesh Property

