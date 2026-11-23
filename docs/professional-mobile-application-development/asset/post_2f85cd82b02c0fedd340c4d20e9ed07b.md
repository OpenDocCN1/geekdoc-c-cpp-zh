
## Linking

Very similar to how the linker in MonoTouch works, Mono for Android creates a custom static version of the Mono Framework that is distributed with your Mono for Android app. It's important to note that the default debug releases of your Mono for Android app will not use the linker and a shared runtime package will be installed. Although this makes repeated deploying much quicker, it's not a true test of your app, because turning on linking may have some unintended side effects. Figure 12-2 shows the build settings for a Mono for Android project in MonoDevelop. Notice the Linker Behavior setting for the Debug configuration. To enable linking, simply uncheck the Use Shared Mono Runtime setting and select Link All Assemblies.

![](img/a2ee65fa12dec630c30eee1873b57f84_375_0.png)

FIGURE 12-2: Linker settings

## Performance

When it comes to performance, research suggests that Mono's JIT compiling is faster than Dalvik's (http://www.koushikdutta.com/2009/01/dalvik-vs-mono.html). In our experience with Mono for Android, both native and Mono for Android apps performed similarly. But to be fair, the apps we have created are not complex, and usually just display data retrieved from a web service.

## Assemblies

Just as with Silverlight, MonoTouch and Mono for Android are subsets of assemblies included in the desktop .NET Framework, basically hybrids of .NET 4.0 and the Silverlight 2 API profile. MonoTouch/Mono for Android are extended subsets of Silverlight and the desktop .NET assemblies to aid in your iOS development. It's important to note that MonoTouch/Mono for Android are not ABI compatible with assemblies compiled for a different profile, such as Silverlight or the desktop .NET Framework. Assemblies you want to use in your MonoTouch/Mono for Android app must be recompiled with the MonoTouch/Mono for Android profile, just as if you were using these assemblies in a Silverlight app.

## Why MonoTouch/Mono for Android?

The true power of these frameworks comes with the ability to share code. As we have stressed in previous chapters of this book, UI is very important to the mobile app experience, and you should not try to plan on a single solution that works on both iOS and Android. However, a great deal of business logic can be abstracted and shared very easily between both your iOS implementation and your Android implementation.

As you become more experienced with a programming language, it becomes easier to follow patterns that have been identified as "good" programming practice. I know from firsthand experience that the first time I developed a project in a new language, it does not meet the quality I hold to other code bases with languages I have more experience with. With that being said, using MonoTouch and Mono for Android enable you to use a language where you already know the best practices, and let you focus on developing a great app.

Do not re-create the wheel and keep business logic outside of the UI. There is a set of rules that we as developers should follow, but if you are unfamiliar with a framework or programming language, following these rules is easier said than done. With MonoTouch and Mono for Android the expectation is that you are already familiar with .NET and C#, so you are able to take your existing knowledge and start developing platform-specific apps without learning a new framework.

## Downsides

As you may have noticed when it comes to mobile development, nothing is black and white. You can perform the exact same task in multiple ways, but many of them come with a downside. Developing with MonoTouch and Mono for Android is no different.

## Waiting for Improvements

When Apple or Google have a press conference to promote the latest and greatest features contained in their respective mobile operating systems, in most situations, it is at that time you can update the SDKs and start working with the new great features if you are working with a native app. When you have selected MonoTouch or Mono for Android as your development platform, you must wait until Xamarin includes these new features in the MonoTouch/Mono for Android SDK.

Xamarin has a fraction of the developers on staff that Apple or Google have to perform development and testing of new features. Although Xamarin strives to keep feature parity complete, sometimes this process takes a bit longer than we as users of the framework would like. Because of the close interaction with xCode for the user interface development, when changes to xCode happen, it tends to take Xamarin a while to develop a product that works correctly. The release of xCode 4 left MonoTouch developers using an older version of the IDE for almost a year until a solution was delivered.

## Licensing

Both MonoTouch and Mono for Android are commercial products and currently require developers to purchase a license for each. The evaluation version of both MonoTouch and Mono for Android enable developers to create apps and deploy to the simulator/emulator only; a fully licensed version is required to deploy to a device.

When a license is purchased, the key is entered within the IDE, and activation occurs over the Internet. The downside occurs if Xamarin goes out of business. What is the "escape" plan if you have to reinstall your machine, and activate the framework when the activation server no longer exists? You are putting the fate of a great deal of development resources in the hands of an external resource. Sure, you can argue the same fact about PhoneGap or Titanium, but because they are open source the projects can persist after corporation backing loses interest.

> As a developer you may not initially think that this could be an issue. Before Xamarin obtained the rights for MonoTouch, the MonoTouch project was in this exact state of limbo, and we were burned on a project. With a newly installed machine, and no way to activate the MonoTouch license we had paid for, there was no way to make changes to an app that had been in the field for about a year. Luckily the app was small, and we were able to rewrite it natively for iOS. The client received their updates, but we lost time rewriting the app.

## Apple Confusion

With developer certificates and provisioning profiles, the hoops a developer has to jump through just to get an app installed on a device may make you start to lose your hair. Although the process of provisioning profiles and certificates can be a pain in the neck, Xcode and other Apple tools have been created to help make this chore a bit easier—whereas the tools contained within MonoDevelop will make you lose even more hair. It's not that they don't function within MonoDevelop, but they are not very user-friendly, and to a new developer on the iOS platform it can be overwhelming.

## Xamarin Mobile

With sharing code being one of the most appealing reasons to use MonoTouch and Mono for Android, the Xamarin team has taken the platform one step forward with the Xamarin Mobile library. This library provides tools to write device-specific functionality once. For example, MonoTouch requires a different set of APIs for getting a contact than Mono for Android does, because they both try to adhere to the native API naming conventions as much as possible. Xamarin Mobile provides a single API that allows you to return the contacts for either iOS or Android. The following code examples show how Xamarin Mobile can be useful.

To get a list of contacts in MonoTouch, you need to use the ABAddressBook object:

```
ABAddressBook addressBook = new ABAddressBook();
ABPerson[] contacts = iPhoneAddressBook.GetPeople();
```

```
foreach (ABPerson item in contacts) {
    // do something with the contact
}
```

In Mono for Android, you need to use the ManagedQuery object to get the contacts:

```
var contacts = ManagedQuery(ContactsContract.Contacts.ContentUri,
    null, null, null, null);
```

```
foreach (Contact contact in contacts)
{
    // do something with the contact
}
```

Xamarin Mobile uses a new AddressBook object that returns the contacts for either iOS or Android:

```
var book = new AddressBook ();

foreach (Contact contact in book)
{
    // do something with the contact
}
```

Xamarin Mobile is currently very early in development and is focusing only on the areas shown in Figure 12-3.

![](img/a2ee65fa12dec630c30eee1873b57f84_378_0.png)

**FIGURE 12-3:** Xamarin Mobile features

With a fundamental understanding of how the Mono framework, MonoTouch, Mono for Android, and Xamarin Mobile interact with one another, you can move on to setting up a development environment.
