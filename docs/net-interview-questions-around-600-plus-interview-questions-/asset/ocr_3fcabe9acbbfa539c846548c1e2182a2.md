Finally we need to install the same in GAC using "gacutil" tool. Below is the figure which shows the same. This installs one version of "ClassLibraryVersion.dll" in GAC.

![](bbox=[0.03, 0.115, 0.95, 0.205])

# Figure 1.14 : Install the same in GAC

Now it is time to create a second version of the DLL. So here is what we will do first we will just return a different string value for this new version DLL. You can see in the below figure I have changed the string to return "This is New Version." secondly we also need to change the AssemblyVersion to "1.1." in the "AssemblyInfo.cs" file. After that again compile the DLL and run the "gacutil" to register this second version of the "ClassLibraryVersion.dll".

![](bbox=[0.02, 0.36, 0.95, 0.65])

# Figure 1.15 : Rename to Assembly Version 1.1

Now when we view the GAC we can see two version of "ClassLibraryVersion" i.e. "1.1.1832.2619" and "1.0.1832.2172" (see figure below).