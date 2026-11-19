
## Adding Fragment Support to Legacy Applications

The choice of whether or not to update older applications is a personal one for the development team. Non-Fragment applications should continue to function for the foreseeable future without error, mostly due to the Android team’s continued policy of supporting legacy applications as much as possible when new platform versions are released. Here are some considerations for developers with legacy applications who are considering whether or not to revise their existing code:

- Leave your legacy application as is, and the ramifications are not catastrophic. Your application will not be using the latest and greatest features that the Android platform has to offer (and users will notice this), but it should continue to run as well as it always has without any additional work on your part. If you have no plans to update or upgrade your old applications, this may very well be a reasonable choice. The potentially inefficient use of screen space may be problematic but should not create new errors.

- If your application has a lot of market traction and you’ve continued to update it as the Android platform has matured, you’re more likely to want to consider the Android Support Library package. Your users may demand it. You can certainly continue to support your legacy application and create a separate new-and-improved version that uses the new platform features, but this means organizing and managing different source code branches and different application packages, and it complicates application publication and reporting, not to mention maintenance and marketing complications. Better to revise your existing application to use the Android Support Library package and do your best to keep your single code base manageable. The size and resources of your organization may be contributing factors to the decision described here.

- Just because you start using the Android Support Library package in your applications does not mean you have to implement every new feature (fragments, loaders, toolbars, and so on) immediately. You can simply pick and choose the features that make the most sense for your application and add others over time via application updates when your team has the resources and inclination.

- Choosing not to update your code to new controls could leave your legacy application looking dated compared to other applications. If your application is already completely customized and isn’t using stock controls—often the case with games and other highly graphical apps—it may not need updating. If, however, you conform to stock system controls, look, and feel, it may be more important for your application to get a fresh look.

## Using Fragments in New Applications Targeting Older Platforms

If you’re just starting to develop a new application and plan to target some of the older platform versions, incorporating fragments into your design is a much easier decision. If you're just starting a project, there's little reason not to use them and quite a few reasons why you should:

- Regardless of what devices and platforms you are targeting now, there will be new ones in the future that you cannot foresee. Fragments give you the flexibility to easily adjust your user interface screen workflows without rewriting or retesting all your application code.
- Incorporating the Android Support Library package into your applications early means that if other important platform features are added later, you'll be able to update the libraries and start using them easily.
- By using the Android Support Library package, your application will not show its age nearly as quickly since you will be incorporating the newer features of the platform and providing them to users on older platforms.

### Linking the Android Support Package to Your Project

The Android Support Library package is simply a set of static support libraries (available as a .jar file) that you can link to your Android application and use. You can download the Android Support Library package using the Android SDK Manager and then add it to the projects of your choice. It is an optional package and not linked by default. Android Support Library packages are versioned like everything else, and they are updated occasionally with new features—and more important, bug fixes.

You can find out more about the latest version package at the Android Developer website: http://d.android.com/tools/support-library/index.html.

There are actually seven Android Support Packages: v4, v7, v8, v13, v17, Annotation, and Design. The v4 package aims to provide new classes introduced in Honeycomb and beyond to platform versions as far back as API Level 4 (Android 1.6). This is the package you want to use when supporting your legacy applications. The v7 package provides additional APIs that are not found within the v4 package and is for supporting newer features all the way back to API Level 7 (Android 2.1); it is organized into the following groups: appcompat, cardview, gridlayout, mediarouter, palette, and recyclerview. The v8 package provides the renderscript package to support Renderscript computation all the way back to API Level 8 (Android 2.2). The v13 package provides more efficient implementations of some items, such as the FragmentCompat, when running on API Level 13 and later. If you're targeting API Level 13 or later, use this package instead. The v17 package provides widgets for building TV user interfaces, such as the BrowseFragment, DetailsFragment, PlaybackOverlayFragment, and SearchFragment. The Annotation package allows you to add metadata annotations to your code, and the Design package allows you to add material design patterns and user interface elements.

To use the Android Support Library package with your application, take the following steps:

1. Use the Android SDK Manager to download the Android Support Repository if you are developing with Android Studio. The Android Support Library item is for use with Eclipse.
2. Find your build.gradle module file (not the build.gradle project file) of your project listed in the Project view of Android Studio and open the file.
3. In the dependencies section, add any support library features that your project needs to include by using their appropriate identifier and version number. For the SimpleFragments application, we have added the support-v4, appcompat-v7, and the design support library packages, each with a specified version of 23.0.0, as shown here:

```
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile "com.android.support:support-v4:23.0.0"
    compile "com.android.support:appcompat-v7:23.0.0"
    compile "com.android.support:design:23.0.0"
}
```

4. Begin using the additional support APIs available to your project. For example, to create a class extending FragmentActivity, you need to import android.support.v4.app.FragmentActivity.

### Note

A few differences exist between the APIs used by the Android Support Library package and those found in the later versions of the Android SDK. However, there are some classes that are renamed to avoid name collisions, and not all classes and features are currently incorporated into the Android Support Library package.

### Additional Ways to Use Fragments

Fragments are great for creating reusable interface components, but there are other ways to use fragments within your application. You can create reusable behavior components without a user interface, in addition to nesting fragments within fragments.

### Behavior Fragments without a User Interface

Fragments are not only for decoupling a user interface component from an Activity. You may also want to decouple application behaviors, such as background processing, into a reusable Fragment. Rather than providing the ID of a resource, you simply provide a unique string tag when adding or replacing a Fragment. Because you are not adding a particular View to your layout, the call to the onCreateView() method is never called.
Just make sure to use the findFragmentByTag() to retrieve this behavior Fragment from your Activity.

### Exploring Nested Fragments

Android 4.2 (API Level 17) introduced the ability to nest fragments within fragments. Nested fragments have also been added to the Android Support Library, making this API capability available all the way back to Android 1.6 (API Level 4). In order to add a Fragment within another Fragment, you must invoke the Fragment method getChildFragmentManager(), which returns a FragmentManager. Once you have the FragmentManager, you can start a FragmentTransaction by calling beginTransaction() and then invoking the add() method, including the Fragment to add and its layout, followed by the commit() method. You can even use the getParentFragment() method from within a child Fragment to get the parent Fragment for manipulation.

This opens many possibilities for creating dynamic and reusable nested components. Some examples include tabbed fragments within tabbed fragments, paging from one Fragment item/Fragment detail screen to the next Fragment item/Fragment detail screen with ViewPager, paging fragments with ViewPager within tabbed fragments, or nesting a behavior Fragment without a UI inside a Fragment with a UI, along with a host of many other nesting possibilities.

### Summary

Fragments were introduced into the Android SDK to help address the different types of device screens that application developers need to target now and in the future. A Fragment is simply a self-contained user interface or behavior, with its own lifecycle, that can be independent of a specific Activity class. Fragments must be hosted within Activity classes, but they give the developer a lot more flexibility when it comes to breaking screen workflow into components that can be mixed and matched in different ways, depending on the screen real estate available on the device. Fragments were introduced in Android 3.0, but legacy applications can use them if they take advantage of the Android Support Library package, which allows applications that target API Level 4 (Android 1.6) and higher to use these more recent additions to the Android SDK. In addition, the APIs with nested fragments provide even greater flexibility when creating reusable components for your applications.

### Quiz Questions

1. What class facilitates coordination between an Activity and its Fragment components?
2. What method call is used for acquiring the class that facilitates coordination between an Activity and its Fragment components?
