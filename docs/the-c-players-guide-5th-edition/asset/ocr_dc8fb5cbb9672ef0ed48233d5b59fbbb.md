might say that we want to add SpaceDude.Common as a dependency of SpaceDudeRPG. To add SpaceDude.Common as a dependency, right-click on SpaceDudeRPG in the Solution Explorer and choose Add > Project Reference. This opens the Reference Manager, allowing you to add all kinds of dependencies, including the kind we want. If you select the Projects tab on the left side, you will see a list of the other projects in the solution, including SpaceDude.Common. By each project is a checkbox, which you can click to add the dependency. Once you're done, you can press the OK button and close the dialog.

![](bbox=[0.305, 0.202, 0.805, 0.4])

You can confirm that the project was added by expanding SpaceDudeRPG's Dependencies node in the Solution Explorer. The new dependency should show up under the Projects node. After doing this, the project will gain access to the code in its new dependency. You can repeat this for any other dependency that you want to add.

# Step 5: Use the shared project code.

At this point, you can start using the code from the shared project. If you moved a class that you were using and changed namespaces, you may need to update (or add) using directives.

Dependencies are one-way. SpaceDudeRPG knows about SpaceDude.Common, but Space Dude.Common does not know about SpaceDudeRPG. The system enforces that. You cannot create two projects that reference each other (or three that form a loop). That is necessary because Visual Studio must figure out what to build first. There must be a definite ordering for which projects to compile first, and circular dependencies would prevent that.

Dependency structure can be as complex as necessary. A project can have a thousand dependencies or a chain of dependencies a thousand links long.

So how do we go about letting the new SpaceDudeRTS game use SpaceDude.Common? We could add SpaceDudeRTS as a third project in the same solution. Building the solution would then compile both games. This configuration is more common for situations like building the iOS and Android versions of the same game, but it could work here as well.

A second approach is to make a new solution for SpaceDudeRTS and then add SpaceDude.Common as an existing project to the solution. Do this by choosing File > Add > Existing Project from the menu, then browsing to find the .csproj file for the shared project. Space Dude.Common would show up in each solution, and changing the code in one would affect the other. That can be problematic because you may not realize you just broke the other game with a change in the common code. The other game's unique aspects are out of sight in another solution. A second limitation is that everybody on your team will need matching folder structures.