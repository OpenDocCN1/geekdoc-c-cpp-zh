writing a .DLL that somehow integrates with the IDE.” From physical standpoint, this assumption is more or less correct. But, unfortunately, it does not reveal anything useful to get you started with extending Visual Studio.

From an architectural standpoint, Visual Studio has a key component called the _Shell_ hosting other components called _packages_. What you perceive as the behavior of the IDE is actually a cooperation (or, perhaps, a symbiosis) of the Shell and hosted packages. The Shell provides the core services, including generic user interface (UI) functions such as window management and command handling, menus, hierarchy management, and so on. Packages add function-specific behavior to the Shell. For example, you can design forms with the Windows Forms Designer package, as shown in Figure 6-1.

![](bbox=[0.146, 0.33, 0.68, 0.545])

FIGURE 6-1: The Shell hosts Packages

The majority of IDE functions are implemented in packages, including the C# or VB project types, testing features, the debugger, and many more — almost everything you take into account as Visual Studio. A majority of third-party extensions loaded into Visual Studio are also implemented in packages. Visual Studio handles all packages in the same way, independently of whether they are shipped with the IDE or installed by a third-party.

# Package Integration

Packages are COM objects, and the information about them is stored in the registry under the Visual Studio key.

You can imagine that complex packages like the C#, VB, F#, or C++ languages with all of their “accessories” could consume many system resources in terms of memory and CPU. If you do not use them, they do not press the CPU. But they might use memory if they sit within the Visual Studio process space. If you create a project using F#, you actually do not need services belonging to other languages, so why load them into the memory at all?