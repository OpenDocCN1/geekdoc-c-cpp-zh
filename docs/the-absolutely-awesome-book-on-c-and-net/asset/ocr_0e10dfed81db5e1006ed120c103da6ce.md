the GAC is a central install location for assemblies which need to be shared between multiple applications:

+   - Individual applications need not distribute and install their own copy of the dependent assembly and can thereby reduce the size of the distribution package and the install size. Of course, different applications might need different versions of dependent assemblies, therefore the GAC supports side-by-side installation of different versions of the same assembly.

+   - Servicing such shared assemblies when a security vulnerability is discovered and fixed becomes more manageable since there is only a single copy of that assembly in a known location, no matter how many applications depend on it. There's no need for each application to release an update with the fix. However, updating an assembly in the GAC usually requires administrator privileges because of the large impact caused by the change.

Assemblies are typically installed to the GAC using Windows Installer which includes a proper reference counting. This is done so that it can be determined when an assembly can safely be removed from the cache because no more applications depend on it. For administrative purposes, a command line utility (Gacutil.exe) is also available.

The storage location for the assemblies depends on the CLR version:

+   - Assemblies in CLR 2.0 GAC are stored in %windir%\assembly

+   - Assemblies in CLR 4 GAC are stored in %windir%\Microsoft.NET\assembly

However, the two directories should never be manipulated manually. Instead Gacutil.exe should always be used.

There is no GAC in .NET Core, nor any other concept resembling it. All assemblies except the ones distributed as part of a .NET Core release are always installed locally to the running application.