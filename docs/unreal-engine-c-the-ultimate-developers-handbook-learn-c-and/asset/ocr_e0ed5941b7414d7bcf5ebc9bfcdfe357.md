```
/** Reference to the UMG asset in the editor */
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Widgets")
TSubclassOf<class UUserWidget> HUDOverlayAsset;
/** Variable to hold the widget after creating it */
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Widgets")
UUserWidget* HUDOverlay;
```

TSubclassOf is a way to have a C++ variable that holds a Blueprint.
We first create a public section. Then we use TSubclassOf , a template class which takes a type as its template parameter. We forward declare UUserWidget class here. This is the class for a HUD Widget – a type of HUD element that can be drawn to the screen. We will create a HUD Widget Blueprint in the Unreal Engine UMG (Unreal Motion Graphics) system in the Unreal Engine editor shortly. Once we do, we will be able to select it from a dropdown to populate the HUDOverlayAsset variable in the Blueprint for our Player Controller once we create it. This is because TSubclassOf creates a variable whose value can be a Blueprint chosen from a dropdown, since it is exposed via EditAnywhere . TSubclassOf has the property that its value can only be of the type specified as its template parameter type (in the pointy brackets), or a class derived from it. Thus, when we select the value for this variable in the Blueprint we create based on MainPlayerController , we can select a Blueprint of any type derived from UUserWidget .

Since the TSubclassOf variable HUDOverlayAsset will hold a Blueprint for a Widget, we can use it to create a new UUserWidget . We will store this widget in the HUDOverlay variable.

We create this Widget and store its variable in the BeginPlay function. Let's declare it now.

+   3. In MainPlayerController.h , under the declaration for the HUDOverlay variable, add:

```
protected:
```