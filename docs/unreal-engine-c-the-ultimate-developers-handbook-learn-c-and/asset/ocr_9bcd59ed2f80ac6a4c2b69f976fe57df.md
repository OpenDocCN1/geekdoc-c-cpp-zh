typically don't use the new keyword. So how to we construct our component?

It turns out that there is a special **Factory function** (a function that creates a new object and returns that object) designed to create new **subobjects** (components belonging to a given object) in the **constructor** of an object. This function is called CreateDefaultSubobject and it is a template function (refer to _Chapter 4 – C++ Programming Basics_ for more information on template functions).

+   3. We will create our new component by adding the following lines to the constructor, just below PrimaryActorTick.bCanEverTick = true; :

```
FirstActorMesh =
CreateDefaultSubobject<UStaticMeshComponent>
(TEXT("FirstActorMeshComp"));
SetRootComponent(FirstActorMesh);
```

The function CreateDefaultSubobject takes a template type parameter, for which we supply UStaticMeshComponent . The argument in the parentheses is a TEXT macro in which we supply a text label for our component (used internally in the labeling of this object). This function call results in the construction of an object of type UStaticMeshComponent and returns its address. We then are able to store that address in the pointer variable we created, called FirstActorMesh .

+   4. Now that we have created our new component, maneuver back into the **Blueprint Editor** for _FirstActor_BP_ and see FirstActorMesh in our **Components** panel:

![](bbox=[0.39, 0.73, 0.6, 0.91])