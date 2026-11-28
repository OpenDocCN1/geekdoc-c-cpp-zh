
There have been many versions of the .NET Framework and its Base Class Library over the years. As of the time of publishing this book, the highest version number available is 4.6.2, released in late 2016. You will continue to see new versions of the .NET Framework come out in the future.

The Base Class Library is the .NET Framework stack's implementation of the .NET Standard, but because it actually pre-dates the .NET Standard (by well over a decade) it has a weird relationship to it. The .NET Standard is actually trying to catch up to the things currently included in the Base Class Library. This is in stark contrast to the other implementations of the .NET Standard Library, which are working to catch up to the .NET Standard.

The .NET Framework version 4.6.2 implements the .NET Standard 1.6. But it also contains a whole lot of additional reusable code as well. (Much more in line with the upcoming .NET Standard 2.0.) Earlier versions of the .NET Framework cover lower versions of the .NET Standard. For example, version 4.6.1 implements the .NET Standard 1.5 (along with a pile of other unique things). Version 4.6.0 implements .NET Standard 1.4 (plus unique things).

The fact that the .NET Framework's BCL contains things above and beyond the .NET Standard means you can also make your code target specific versions of the .NET Framework. This allows you to take advantage of the extra content in the BCL, but at the cost of losing portability to other stacks.

## The Framework Class Library

Closely related to the Base Class Library, the Framework Class Library (FCL) is the total set of all reusable code that ships as a part of the .NET Framework. It includes the entirety of the Base Class Library (including everything in the .NET Standard Library and more) as well as the libraries for the various app models that exist in the .NET Framework stack, such as WPF and ASP.NET.

In some contexts, people use this term interchangeably with the Base Class Library to generally refer to reusable .NET Framework code, though the two names are technically different.

## .NET Core

The .NET Core is the second stack that we'll look at here. This is a comparatively recent stack that is aimed at reaching macOS and Linux. Development on .NET Core was started in 2014, with version 1.0 coming out in June 2016, and 1.1 being released in November 2016. .NET Core is in heavy active development, so you should expect more updates to this.

The .NET Core stack supports the .NET Standard Library, and meets .NET Standard 1.6 at the time of publishing this book. Future versions should support .NET Standard 2.0 when it becomes available.

Contrasted with the .NET Framework stack, .NET Core doesn't have nearly as many unique APIs beyond the .NET Standard Library. (And beyond the app models it supports.)

## Xamarin

The final stack that we'll discuss is the Xamarin stack, which targets mobile devices like iOS and Android.

This is a stack that is built on the open-source Mono project, which is an open-source implementation of the .NET Framework. The Xamarin stack is designed primarily for mobile devices, especially for iOS and Android. This stack, as well as Mono itself, has largely been implemented by the company Xamarin, which was bought out by Microsoft in February of 2016, and is now a subsidiary of Microsoft.

This change has made Xamarin now a part of Visual Studio, which means that Xamarin development is now just a part of your Visual Studio license. If you're using Visual Studio Community, you get it for free. If you've paid for Visual Studio Professional or Visual Studio Enterprise, it is included there as well.

The Xamarin platform supports .NET Standard 1.5, and will support .NET Standard 2.0 in the future.

## App Models

The .NET Platform supports a wide variety of app models. An _app model_ is an additional library for creating a specific type of application. In addition to additional reusable code, app models tend to also provide additional infrastructure, such as security and deployment models as well.

While the .NET Standard Library contains code that is useful for all types of applications, the code contained in a specific app model is usually only relevant for a single specific type of application. Stated differently, while the .NET Standard Library is worth learning no matter what kind of work you're doing in C#, there's little value in learning the details of any specific app model besides the ones you are actually putting to use.

This book doesn't cover any of the app models in any great depth with the exception of console apps, which probably doesn't truly count as an app model. There are two reasons for this. First is just the sheer scope of the different app models. You could produce long tomes for each individual app model. (You don't have to look far to find books about WPF that are 1500+ pages long, and that assume you already know how to program in C#.) This book just simply can't do justice to any of the app models, much less _all_ of the app models.

The second reason is that app models are compartmentalized. This book is intended to be useful for all C# programmers. You will probably eventually go on and learn about at least one app model in depth later on, but you almost certainly won't go learn all of the app models. For any specific app model, the majority of C# programmers will never need to use it.

## GUI App Models: WinForms, WPF, and UWP

The .NET ecosystem supports a number of GUI applications (GUI being a “Graphical User Interface” with buttons, checkboxes, list boxes, etc.). The oldest of these is Windows Forms (WinForms) and was introduced in the very early days of .NET. Windows Forms is now in maintenance mode, meaning bug fixes are still being performed on it, but no new features are currently expected for Windows Forms.

Windows Presentation Foundation (WPF) is a newer GUI app model that is somewhat more complicated than WinForms, but significantly more powerful and flexible. Generally speaking, WPF (or UWP) is preferred to Windows Forms for new UI development.

The Universal Windows Platform (UWP) is a third GUI app model. It has a lot in common with WPF (most of the same controls and the same XAML markup language). UWP is perhaps not quite as powerful as WPF, but is designed to be able to target a wide variety of platforms (hence the “universal” part of its name) including Windows desktops, laptops, tablets, phones, the Xbox One, Internet of Things devices, and HoloLens. If you know you only need to target Windows PCs, then WPF might be a better choice for you. If you know you want to reach these other platforms, then UWP makes more sense.

Windows Forms and WPF are only available in the .NET Framework stack. UWP works in the .NET Framework as well as with .NET Core.

## ASP.NET and ASP.NET Core

If you are making a web application with C#, then ASP.NET is probably the app model to look at. The ASP.NET app model is a part of the .NET Framework stack, but ASP.NET Core is an alternative implementation that runs on the .NET Core stack. The two have some small differences, but are currently becoming more aligned, rather than different.

ASP.NET allows you to do web development with C# on the backend, and JavaScript, HTML, and CSS on the frontend.

### iOS and Android App Models

The Xamarin stack supports iOS and Android app models. These allow you to make C# code that runs on these devices. The Xamarin stack itself contains quite a bit of code beyond the .NET Standard Library that is Xamarin specific. This is done to reduce the amount of iOS or Android specific stuff in your mobile apps. But Xamarin's app models do allow for and support features unique to just Android and just iOS for making these specific app types.

## Visual Studio Components and Project Types

The last item we should talk about here is a brief discussion on how to begin actually making applications using the different stacks or the different app models. This book doesn't get into the details of these different app models. But I do want to point out that in order to utilize them, you will need to get them installed (re-running the installer and look for the stack or app model in the list of components to install) and then create a project of the right type to begin working with a particular app model.

Installing every single stack and every single app model will take up a lot of space. If you've got the space, you can install everything. Otherwise, it makes more sense to just install the workflows and components that you are actually using.
