used ARotatingActor::StaticClass for it. This gives us a variable for the class we would like to get all Actors of.

+   The third argument is an array of type TArray<AActor*> which will be filled in by the function. We created one of these called ActorsOfClass as a local variable.

After calling GetAllActorsOfClass , our ActorsOfClass array should contain pointers to all Actors in the world of the class type we specified. These are stored in the form of pointers to the AActor type. We then loop through all elements in ActorsOfClass , casting each one to the ARotatingActor type. We do this because we wish to access the ToggleRotate function, which is defined in the ARotatingActor class, not AActor . We check to see if the cast is successful, and if so, we call ToggleRotate on that object.

Compile this code, and in the Unreal Engine editor, open the MainCharacter_BP Blueprint. Add the following nodes to the Event Graph :

![](bbox=[0.222, 0.462, 0.778, 0.638])

Figure 11.2: Calling ToggleAllRotators from Blueprints

This way, we can simply use the R key to call this function, which we made BlueprintCallable in C++. Now press Play and notice that the RotatingActor_BP in the world starts and stops rotating with the press of the R key. In fact, you can duplicate the RotatingActors_BP instance as many times as you like, and you will find that pressing R toggles the rotation of all of them, thanks to our use of GetAllActorsOfClass .

Direct Class Communication is useful and simple. However, functions like GetAllActorsOfClass can be inefficient, especially if there are hundreds or thousands of Actors of the class you are getting. There