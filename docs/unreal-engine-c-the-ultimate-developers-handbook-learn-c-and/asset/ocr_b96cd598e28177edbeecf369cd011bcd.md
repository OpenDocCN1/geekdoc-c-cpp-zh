We will need to set up our project to include the code for the UMG-related classes. We can do this by opening our FirstGame.Build.cs file. Find it in Visual Studio in the Solution Explorer, in Games -> FirstGame -> Source -> FirstGame -> FirstGame.Build.cs .

![](bbox=[0.35, 0.18, 0.65, 0.49])

# Figure 9.37: Finding FirstGame.Build.cs in the Solution Explorer

Notice the PublicDependencyModuleNames call to AddRange . This file is a C# file, but the language is similar to C++. We don't need to do any C# coding. We simply need to add "UMG" to the list in this function call. We will also create a similar line to this one, using PrivateDependencyModuleNames , and add "Slate" and "SlateCore" to this one. The code should look like the following:

```
"PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "HeadMountedDisplay", "UMG" });
```

```
PrivateDependencyModuleNames.AddRange(new string[] { "Slate", "SlateCore" });
```

Now that we have created the code for adding a Widget to the Viewport , we need to actually create a MainPlayerController Blueprint based on MainPlayerController . We also need to create the Widget