> NOTE For creating apps using XAML on iPhone and Android, you should read Chapter 37, "Xamarin.Forms." However, be sure to read this chapter first, because the Xamarin.Forms chapter only explains the differences.

# # Windows Runtime

Windows apps also make use of the Windows Runtime (WinRT). The Windows Runtime is a platform created using C++ with a new generation of COM objects. With this, the Windows Runtime is not only available for .NET applications but also for C++ and applications created with JavaScript. For accessing the Windows Runtime from these different platforms, a compatibility layer was created: the language projection. With language projection, the API offered by the Windows Runtime looks like a .NET API.

That the runtime looks like .NET is because of the language projection. Metadata of the Windows Runtime is created in the same form as with .NET. You can use the same tools (for example, ildasm) to read metadata information from the Windows Runtime. Dynamically reading metadata already has a history with COM. There, metadata was accessible from type libraries. This metadata technology was not as powerful as metadata was when it was implemented with .NET. With .NET, metadata is used for custom attributes, data binding, serialization, and reflection. With WinRT, this is similar. To reflect metadata at runtime, Dynamic Programming.” The Windows Runtime is now using the same format for its metadata as .NET. Thus, you can open the .winmd files (metadata files for the Windows Runtime) using the ildasm command line to see the API calls with their parameters. You can find the Windows Metadata files in the directory %ProgramFiles(x86)%\Windows Kits\10\References\.

Language projection maps Windows Runtime types to .NET types. For example, in the file Windows.Foundation.Contract.wmd you'll find the IIterable and IIterator interfaces in the namespace Windows.Foundation.Collections. These interfaces look very similar to the .NET interfaces IEnumberable and IEnumberator. Indeed, they are automatically mapped with language projection.

The Windows Runtime doesn't contain any collections. Instead, collections are implemented by the different platforms that use the Windows Runtime—for example, C++, JavaScript, and .NET.

Not all the interfaces of the contracts can be directly mapped. Chapter 22, “Files and Streams,” showed files and streams with the Windows Runtime from the namespace Windows.Storage.Streams. To use the Windows streams together with .NET streams, you can use extension methods such as AsStream, AsStreamForRead, and AsStreamForWrite.

> NOTE Creating Windows apps, your app uses .NET Core APIs and Windows Runtime APIs.

# # Hello, Windows

Let's start creating a new Windows App with Visual Studio 2017. Select the Universal Windows Platform project. The first question asked is the target and minimum platform to support (see Figure 33-1). With every newer version, you get more features. However, you need to pay attention what version of Windows 10 your users have. They can't install and run your Windows 10 app if the platform version is not supported.

With the target version you select, you specify the API version that can be used by the app. With the minimum version you specify the build version where the app can be installed and to run. If you set the target and minimum version to different values, you need to write adaptive code. Before invoking an API, you need