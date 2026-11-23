
```
{
    string input = sender.Text;
    var racers = racers.Where(
        r => r.FirstName.StartsWith(input,
            StringComparison.CurrentCultureIgnoreCase))
        .OrderBy(r => r.FirstName).ThenBy(r => r.LastName)
        .ThenBy(r => r.Country).ToArray();
    }

    if (racers.Length == 0)
    {
        racers = racers.Where(r => r.LastName.StartsWith(input,
            StringComparison.CurrentCultureIgnoreCase))
        .OrderBy(r => r.LastName).ThenBy(r => r.FirstName)
        .ThenBy(r => r.Country).ToArray();
    }

    if (racers.Length == 0)
    {
        racers = racers.Where(r => r.Country.StartsWith(input,
            StringComparison.CurrentCultureIgnoreCase))
        .OrderBy(r => r.Country).ThenBy(r => r.LastName)
        .ThenBy(r => r.FirstName).ToArray();
    }

    sender.ItemsSource = racers;
}
```

When you run the app and enter Aus in the AutoSuggestBox, the query can't find first or last names starting with this text, but it does find countries. Formula 1 champions from countries starting with Aus are shown in the suggestion list, as shown in Figure 36-23.

![](img/f39ef1cbdb002552be11a83e02969baf_1358_0.png)

FIGURE 36-23

In cases where the user selects one of the suggestions, the OnSuggestionChosen handler is invoked. The suggestion can be retrieved from the SelectedItem property of the AutoSuggestBoxSuggestionChosenEventArgs:

```
private async void OnSuggestionChosen(AutoSuggestBox sender,
    AutoSuggestBoxSuggestionChosenEventArgs args)
{
    var dlg = new MessageDialog($"suggestion: {args.SelectedItem}");
    await dlg.ShowAsync();
}
```

No matter whether the user selects a suggestion, the OnQuerySubmitted method gets invoked to show the result. The result is shown in the QueryText property of the AutoSuggestBoxQuerySubmittedEventArgs argument. In case a suggestion was selected, this is found in the ChosenSuggestion property:

```
private async void OnQuerySubmitted(AutoSuggestBox sender,
    AutoSuggestBoxQuerySubmittedEventArgs args)
{
    string message = $"query: {args.QueryText}";
    if (args.ChosenSuggestion != null)
    {
        message += $" suggestion: {args.ChosenSuggestion}";
    }
    var dlg = new MessageDialog(message);
    await dlg.ShowAsync();
}
```

## SUMMARY

This chapter provided more information on writing Windows apps. You've seen how the life cycle is different compared to Windows desktop applications, and how you need to take action on the Suspending event.

Interaction with other apps was covered by using share contracts. The DataTransferManager was used to offer HTML data for other apps. Implementing a share target contract enables the app to receive data from other apps.

This chapter showed you some features with compiled binding, such as binding properties to methods and phasing.

The next chapter continues with XAML for mobile devices using Xamarin for iPhone and Android.

## Xamarin.Forms

### WHAT'S IN THIS CHAPTER?

- Tools for Xamarin development
- Application architectures with Android and iOS
- Using Xamarin.Forms
- Pages
- Navigation
- Layout
- Views
- Data binding and commands

### WROX.COM CODE DOWNLOADS FOR THIS CHAPTER

The wrox.com code downloads for this chapter are found at www.wrox.com on the Download Code tab. The source code is also available at https://github.com/ProfessionalCSharp/ProfessionalCSharp7 in the directories Xamarin and PatternsXamarinShared.

The code for this chapter is divided into the following major examples:

- AndroidSample
- iPhoneSample
- BooksAppX (Xamarin.Forms)

### STARTING WITH XAMARIN DEVELOPMENT

Mobile app development is shared mainly between two products: iOS from Apple and Android from Google. Native development on iOS is done using the programming languages Objective-C or Swift and Cocoa and Cocoa Touch frameworks. Cocoa is the name of Apple's API. When developing for Android, you use the Android Software Development Kit from Google, and Java is the main programming language.

Instead of rewriting the code using different programming languages, you can use C# and XAML. Xamarin offers cross-platform development, and you can still use the native APIs.

As Xamarin was bought by Microsoft, and because the Xamarin tools integration in Visual Studio is becoming better and better, productivity can be increased with many apps using cross-platform technologies.

This chapter gives you an introduction to start creating Xamarin apps. Using the foundation you learned from other chapters about C#, .NET Core, and XAML, you can start your app development with Xamarin after reading this chapter. There is a lot more that is covered in other books that cover only Xamarin, but this a good start.

> NOTE To create and compile the samples from this chapter, you need to have the Mobile Development with .NET workload installed on your Windows system. As an alternative, you can use Visual Studio for Mac. Having an Android phone helps to run the Android apps. To create and compile the iOS samples, you need a Mac for compilation, and an iPhone is useful as well.

### Architecture Xamarin with Android

When you're creating Xamarin apps for Android phones, it's good to know what happens behind the scenes. Figure 37-1 gives you an overview architecture. Android is running on the Linux kernel. From Google you can see the Android SDK running on top of the Android Runtime (ART). The left side of this figure shows the .NET part—the .NET APIs that make use of the .NET Mono runtime. The Mono runtime and the ART run parallel in the process of your app. A Mono Callable Wrapper (MCW) is used to invoke the Android SDKs from .NET. It's also possible the other way around: To get into .NET from Android, use an Android Callable Wrapper (ACW). Probably you have used .NET with COM (the Component Object Model from Microsoft sometime in the past. Here, the architecture is very similar with Runtime Callable Wrappers (RCW) and COM Callable Wrappers (CCW). To make it easy to get into the Android SDK from .NET, Xamarin created Android Bindings.

![](img/f39ef1cbdb002552be11a83e02969baf_1362_0.png)

FIGURE 37-1

In case you want to use an existing Java library that is not part of the Android SDK to be called from .NET, you can create an MCW.

Xamarin.Android makes the Java APIs from Android available for .NET, and it's huge. You can find the APIs at https://developer.xamarin.com/api/root/MonoAndroid-lib/. I mention just a few important namespaces here: The Android.App namespace with the Activity class, the Service class for long-running background operations, and the Android.Widget namespace with UI elements. The documentation on the Xamarin site misses a lot of information that you can directly read at the source: https://developer.android.com/reference/packages.html. As the types are mapped, the information from https://developer.android.com applies.

### Architecture Xamarin with iOS

The architecture of Xamarin apps on iOS is different. Because of security restrictions on iOS, it's not allowed to execute dynamic generated code on the device. That's why Xamarin uses an ahead-of-time (AOT) compiler to compile the IL code that is created from the C# compiler to native code. This gives a great runtime performance and better startup times, but it also has some restrictions. C# compiles generics to generic IL types. Using generic types with a just-in-time (JIT) compiler, the generics are resolved when the IL code is compiled at runtime. Using an AOT compiler, the IL code needs to be compiled before it is deployed on the device. That's why generics can't be used in some scenarios. For example, it's not possible to create generic methods in classes that derive from NSObject. Generics also cannot be used with P/Invoke. With Android, iOS, P/Invoke is used to define a method with C#, but it uses its implementation from Objective-C. Also, reflection is limited. You can't emit code with reflection; dynamic code generation is not allowed. Some more features from the Mono iOS Runtime are disabled—for example, the metadata verifier and the JIT engine—because the IL code is already precompiled.

Figure 37-2 gives an overview picture of the iOS architecture with Xamarin. iOS uses a UNIX-like kernel with the Objective-C runtime and iOS APIs on top. The .NET APIs bind to the iOS APIs to offer the same functionality and use the AOT compiler with a reduced Mono runtime.

![](img/f39ef1cbdb002552be11a83e02969baf_1363_0.png)

You can find the documentation for Xamarin.iOS at https://developer.xamarin.com/api/root/ios-unified/. Many SDKs are available from Xamarin for iOS. The main section for the user interface is the UIKit namespace. You can find information from Apple at https://developer.apple.com/documentation/uikit.

Luckily, you can use C# and XAML to develop for these platforms. Xamarin offers cross-platform development, but it still uses all the features from the platforms.

> NOTE You might wonder why the iOS classes for the user interface have the UI prefix. The reason is that Objective-C—the programming language used to implement native iOS apps—doesn't support namespaces. For avoiding conflicts with other classes, classes for the user interface have the UI prefix, and classes from other areas have other prefixes. Classes from the Xamarin.iOS.Contacts namespace have the prefix CN—for example, CNContact.
