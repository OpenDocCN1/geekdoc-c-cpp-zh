# .NET Standard

The .NET Standard is not an implementation; it's a contract. This contract specifies what APIs need to be implemented. .NET Framework, .NET Core, and Xamarin implement this standard.

The standard is versioned. With every version additional APIs are added. Depending on the APIs you need, you can choose the standard version for a library. You need to check whether your platform of choice supports the standard of the needed version.

You can find a detailed table for the platform support for the .NET Standard at `https://docs.microsoft.com/en-us/dotnet/standard/net-standard`. The following are the most important papers you need to know:

+   - .NET Core 1.1 supports .NET Standard 1.6; .NET Core 2.0 supports .NET Standard 2.0.
+   - .NET Framework 4.6.1 supports .NET Standard 2.0.
+   - UWP build 16299 and later supports .NET Standard 2.0; older versions support only .NET Standard 1.4.
+   - With Xamarin to use .NET Standard 2.0 you need Xamarin.iOS 10.14 and Xamarin.Android 8.0.

NOTE Read detailed information on the .NET Standard in Chapter 19.

# NuGet Packages

In the early days, assemblies were reusable units with applications. That use is still possible (and necessary with some assemblies) when you're adding a reference to an assembly for using the public types and methods from your own code. However, using libraries can mean a lot more than just adding a reference and using it. Using libraries can also mean some configuration changes, or scripts that can be used to take advantage of some features. This is one of the reasons to package assemblies within NuGet packages.

A NuGet package is a zip file that contains the assembly (or multiple assemblies) as well as configuration information and PowerShell scripts.

Another reason for using NuGet packages is that they can be found easily; they're available not only from Microsoft but also from third parties. NuGet packages are easily accessible on the NuGet server at `http://www.nuget.org`.

From the references within a Visual Studio project, you can open the NuGet Package Manager (see Figure 1-4). There you can search for packages and add them to the application. This tool enables you to search for packages that are not yet released (include prerelease option) and define the NuGet server where the packages should be searched. One place to search for packages is your own shared directory where your internal used packages are placed.

NOTE When you use third-party packages from the NuGet server, you're always at risk if a package is available later. You also need to check about the support availability of the package. Always check for project links with information about the package before using it. With the package source, you can select Microsoft and .NET to only get packages supported by Microsoft. Third-party packages are also included in the Microsoft and .NET section, but they are third-party packages that are supported by Microsoft.