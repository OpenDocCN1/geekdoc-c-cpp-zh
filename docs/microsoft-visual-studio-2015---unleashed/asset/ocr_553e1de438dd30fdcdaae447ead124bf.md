Core 5. Developers can pick and choose only the components and features (packages) on which their application depends. You do so using the familiar NuGet package manager. You can then ship those features along with your application (instead of requiring a full machine install). This provides a couple advantages: you can run various versions of .NET Core 5 and the .NET Framework side by side on a single machine; and, individual components of the .NET Core can be upgraded, installed, and used separately without requiring a full revision of the framework (or patching on the server).

The .NET Core consists of a subset of .NET libraries called CoreFX. It also includes an optimized runtime called CoreCLR. The CoreFX libraries can be installed as individual NuGet packages (as `System.[module]`).

The .NET Core has a much smaller footprint (11 MB instead of nearly 200), and its memory requirements are also much smaller. It has been specifically optimized for running ASP.NET applications in the cloud by requiring lower memory consumption and higher throughput.

+   - .NET Core 5 on other platforms—Microsoft is also releasing the .NET Core 5 framework for both Linux and Mac OS X. This gives developers the ability to develop and execute .NET applications on these platforms. Microsoft has worked with the Mono community to develop these versions of the framework.

# The .NET Execution Environment (DNX)

Microsoft has created the .NET Execution Environment (DNX) to bundle versions of the framework, the CLR, and an SDK to provide the necessary bits to build and execute ASP.NET applications on Windows, Mac, and Linux. DNX simplifies the packaging of these items. It also allows you to build on one platform and run the application on another platform, provided you are using the same DNX version.

Upcoming sections will examine targeting various versions of the framework and runtime using DNX while developing, debugging, and releasing code. We will also cover using NuGet to select the right modular framework packages for your application.