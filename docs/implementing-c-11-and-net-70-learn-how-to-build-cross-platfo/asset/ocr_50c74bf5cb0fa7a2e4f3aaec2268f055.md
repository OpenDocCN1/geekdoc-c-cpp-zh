By default, we have a couple of files with the code in the root folder. MauiProgram.cs is the file that contains the entry point into the application that is shared by all platforms. App.xaml is the base file used by the app. It contains links to all shared resources, such as specific fonts and styles. It has a code-behind file with the name of App.xaml.cs. This file tells the application which shell layout to load.

AppShell.xaml file represents the main application layout. Its purpose is to provide a common structure to all pages of your application. It is not meant to represent the application UI by itself. For this purpose, we have MainPage.xaml file in our example. Just like all other XAML files, it has a code-behind C# file with a CS extension.

MAUI project also has Platforms folder, which has platform-specific entrypoint code and any other native code that is applicable to platforms. Its structure can be demonstrated as shown in figure 4.4:

![](bbox=[0.385, 0.4, 0.615, 0.715])

Figure 4.4: The structure of Platforms folder