These .sln and .csproj files can be edited in a text editor, though it is usually done through Visual Studio, which gives you a fancy graphical interface to avoid typos and errors.

MSBuild allows you to define build configurations. Each build configuration has its own unique settings. When you compile your project or solution, you tell it which build configuration to use.

By default, most solutions and projects will have two build configurations: Debug and Release. Unless you change things, there are only two differences between these configurations. The Debug configuration does not optimize code, while Release does. Optimizing the code can make debugging (Bonus Level C) a bit harder, but it also makes it run faster. The Debug configuration also defines the DEBUG symbol (Level 47) while Release does not.

Modifying these two configurations is common. You can also create additional build configurations, though this is less common. Debug and Release are usually enough. You can also delete Debug and Release and replace them with something new, but this is rare. Other than convention, there is nothing special about these configurations.

When building, you also pick a specific architecture (Level 49) to target. The default is “Any CPU,” which is agnostic to any particular architecture and should run anywhere. Most of the time, this is what you should use. After all, that is the purpose of the CLR in the first place. If you reference a native library that targets a specific architecture, you also need to restrict your own code to just that architecture.

Every time you compile, you choose which configuration and architecture to use. The current one is shown (and changeable) in the toolbar at the top of Visual Studio by the Run button:

![](bbox=[0.382, 0.475, 0.615, 0.502])

Each project can define settings for every build configuration and architecture (platform) pairing. That gives you control over how it should compile under any scenario.

You can also override which configuration and architecture each project uses for any build at the solution level. If you want to tweak these settings, you can edit the .sln file by hand (not recommended) or edit it through Visual Studio by right-clicking on the top-level solution node in the Solution Explorer and choosing Configuration Manager.

While it makes sense to use the Debug configuration while creating your program, you will usually want the Release configuration when you publish your program.

# PUBLISH PROFILES

Once you have defined the needed build configurations (the defaults are a good starting point), you are ready to deploy. Rather than re-choosing the details every time you publish, you define a publish profile, which you can subsequently reuse. The easiest way to define these profiles is to right-click on the project to publish in the Solution Explorer and choose **Publish**. This opens the following dialog: