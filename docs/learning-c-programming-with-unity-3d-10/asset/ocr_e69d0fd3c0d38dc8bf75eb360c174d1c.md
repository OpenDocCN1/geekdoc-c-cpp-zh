With this we'll get the behavior we found in EventListener's Update() function earlier.

![](bbox=[0.33, 0.13, 0.67, 0.55])

The key difference here is the fact that this evaluation is not happening in the Update() loop of the light. However, we have a dreadful problem. If we duplicate this light, the Main Camera's EventDispatcher will send the same EventArg to all of the EventListeners.

To solve this problem, we have to come up with a few different solutions. First is the fact that there will be multiple lights in the scene. This means that GameObject.Find will not be able to return everything in the scene. Next is our bool that prevents the event from firing multiple times.

The isClose is now a property relative to the light, not the Main Camera, so we'll move that to the EventListener class living on the light itself. Next we'll want to iterate through an array of lights, so that means a different system to finding each light in the scene.

FindByTag is a much better system, so we'll want to select all of the lights in the scene and assign them a new tag.