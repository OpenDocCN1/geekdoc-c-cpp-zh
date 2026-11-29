
One more thing to note is the method name; if the method has no parameters, then the method name will look like “methodName.” If the method has one parameter, then you simply attach a semicolon to the end, and the method name is “methodName:.” Finally, if the method has more than one parameter, then the method name would be “methodName:secondParameter:.” You need to correct exported Objective-C method names to C# methods, so it’s good to remember this.

Now that you have looked through the header file, you can go and create the C# interface. Listing 11-17 shows the finished interface file that we will use with btouch.

## LISTING 11-17: Flurry C# interface

```
// Binding to the FlurryAPI Analytics SDK from Flurry
// MIT X11 licensed
// Copyright 2009 ChrisNTR
using System;
using MonoTouch.Foundation;
using MonoTouch.UIKit;

namespace MonoTouch.Binding
{

    [Static][BaseType (typeof (NSObject))]
    interface FlurryAPI
    {

        [Static][Export ("startSession:")]
        void StartSession(string apiKey);

        [Static][Export ("logEvent:")]
        void LogEvent(string eventName);

        [Static][Export ("logEvent:withParameters:")]
        void LogEvent(string eventName, NSDictionary parameters);

        [Static][Export ("logEvent:message:")]
        void LogEvent(string errorId, string message);

        [Static][Export ("setUserId:")]
        void SetUserId(string userId);

        [Static][Export ("setEventLoggingEnabled:")]
        void SetEventLoggingEnabled(bool enabled);

        [Static][Export ("setServerURL:")]
        void SetServerUrl(string url);

        [Static][Export ("setSessionReportsOnCloseEnabled:")]
        void SetSessionReportsOnCloseEnabled(bool enabled);

    }
}
```

There are a few things you should notice from the interface file. Most of what you see should make sense following on from the Objective-C header file. Since Objective-C doesn't have namespaces, you can see that one has been added in. Since the Flurry API is a completely static class, all the methods have been decorated with the [Static] attribute so that when btouch runs through the interface creating the bindings, it creates this class and corresponding methods as static. Since the API also has the base type of NSObject, you simply add the [BaseType()] attribute and pass in the NSObject type. The only other attribute that needed to be added was the [Export ()] attribute. Following from the note mentioned earlier in this section on method names, you can see in Listing 11-17 how these are translated for each method.

Now that the C# interface file has been created, you want to run the btouch tool against it. To do this you need to use the terminal, which is similar to the command-line window on Windows. Navigate to where you saved the interface file; the interface file is simply called Flurry.cs in these examples. The line you need to run looks like this

```
/Developer/MonoTouch/usr/bin/btouch Flurry.cs
```

where Flurry.cs is the C# interface file and /Developer/MonoTouch/usr/bin/btouch is the location to the btouch application to run. You won't see a confirmation, but if you have a look in the directory, you should see a dll named Flurry.dll. This will be the assembly of the Objective-C bindings of the API.

You can now go ahead and reference the new dll in a project to enable coding against the library in C#. In addition to adding the reference, you need to add in the static library libFlurry.a from the Flurry 1.4 SDK into the same folder as your project, but you will not need to include it into the project. It will be used when extra arguments are added to the project. The extra arguments you need to add to the project enable MonoTouch to build the project to allow bindings to third-party libraries. These extra arguments look like this:

```
-gcc_flags "-L${ProjectDir} -lFlurry -ObjC"
```

and this needs to be added in the iPhone Build section of the project settings. You should notice that you don't need to include the full name of the library libFlurry.a. You just need to add in a hyphen and lower case l followed straightaway with the library name stripped of its extension and the pre-appended “lib”.

To code against the new Objective-C binding, since the namespace is MonoTouch.Binding, you can type in MonoTouch.Binding.FlurryAPI.StartSession(“YourAPIKey”) to start using analytics on the iPhone. The best way to take this all in is to use the API with a real iPhone project. Listing 11-18 shows the API being used and the download material contains the extra arguments in the project added in with the static library.

## LISTING 11-18: Using the created Flurry API in a project

```
using MonoTouch.Binding;
using MonoTouch.Foundation;
using MonoTouch.UIKit;

...

public override bool FinishedLaunching (UIApplication app,
NSDictionary options)
{
    // API Key from ProjectAPIKey.txt
    var apiKey = "Your API Key here";

    // Call the Flurry API to start the session.
    FlurryAPI.StartSession(apiKey);

    window.MakeKeyAndVisible ();

    return true;
}
```

Although this shows how to bind to a third-party Objective-C library with btouch, there is still a lot that cannot be covered in this book, which you can find on the MonoTouch web site here, http://bit.ly/objc-binding. Hopefully this example is useful in getting you started with converting third-party libraries for use with MonoTouch.

## SUMMARY

Allowing applications to talk to each other is great way of allowing communication between the native Apple applications to keep a consistent and intuitive user experience. Allowing access to the user's address book and music collection can enable unique application experiences and allow your application to make a much more personal connection with the user.

## 12

## Localizing for an International Audience

### WHAT'S IN THIS CHAPTER?

- Defining internationalization and localization
- Displaying translated text and images
- Formatting dates, times, and numbers
- Extracting text for translation

Localization and internationalization sound similar; however, they describe different parts of the multilingual software development process.

Internationalization describes the writing of software that supports multiple languages and display formatting. It is a task generally undertaken by software architects and developers and influences the way that applications store and represent their user interface and data. Attributes of internationalized code include:

- All display text is stored separately from the code, so that it is easy to update.
- Images, videos, colors, and icons are easily updatable.
- Sorting of lists is language-sensitive.
- Date and time formatting (and measurement) and time calculations take the current user's settings into account.
- Number and currency formats (symbols, commas, and points) are flexible and appropriate for the user.
- Measurements (temperature, weight, distance) can be represented in different units.
- Appropriate input and display of addresses, telephone numbers, and government identification numbers.

It should be possible to release an internationalized application in many different countries/languages, once it has been localized.

Localization is the process of translating the text into a target language, updating images and other cultural references. It is a task usually performed by translators and/or native speakers of the target locale. Important aspects of localization include:

- Translating the text into the target language.
- Using appropriate cultural references (colors, imagery, writing style).
- Providing parameters/guidance for localized requirements such as tax rates and applicability (assuming the internationalization process for the application made it flexible enough to cope with such localized business rules).

Globalization is another term that is sometimes used to describe both internationalization and localization. In the .NET Framework the System.Globalization namespace contains the classes used to create multilingual applications.

Figure 12-1 shows some of the built-in applications with different language and region settings. This chapter shows you how to achieve similar results for your applications, vastly expanding the market for your iPhone OS applications!

![](img/8f0825854326e68f873b72966000c7ec_289_0.png)

> The terms internationalization and localization are often shortened to i18n and L10n, respectively — the numbers refer to the number of characters between the first and last letter of each word.
