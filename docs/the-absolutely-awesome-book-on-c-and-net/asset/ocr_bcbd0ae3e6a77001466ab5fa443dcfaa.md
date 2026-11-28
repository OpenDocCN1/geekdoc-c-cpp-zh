![](bbox=[0.115, 0.075, 0.885, 0.415])

# Figure 6: Package Sources configuration in the Visual Studio Options dialog

There's no need to add installed NuGet packages to source control, as they would only make the repository larger. The NuGet Package Manager will write the information about the installed packages to the packages.config file inside the project folder:

```
<?xml version="1.0" encoding="utf-8"?>
<packages>
    <package id="Newtonsoft.Json" version="10.0.3"
      targetFramework="net461" />
</packages>
```

At the start of a build, the NuGet Package Manager will make sure that all listed packages are available locally. If any of them are missing, it will automatically download them. This process is called 'package restore'. To ensure that all developers are using the same version of all packages, this file is the only one that needs to be added to source control along with your project.

In .NET Core projects, this file is not necessary anymore. Installed package dependencies are saved directly to the project file instead.