> NOTE You'll also find Xamarin.iOS (classic) is different from Xamarin.iOS, which is also marked as “unified.” Xamarin.iOS (classic) was only for the iPhone, whereas the newer version Xamarin.iOS uses a unified API for the iPhone, iPad, and the Mac. The classic API is also limited to 32-bit, which can no longer be used anymore in the App Store.

# # Xamarin.Forms

Using Xamarin, you can use Xamarin.Android to create Android apps, Xamarin.iOS to create iOS apps, or Xamarin.Forms to create apps for Android, iOS, Windows, and more platforms.

With Xamarin.Android, you have the complete API and all controls of the Android SDK available. With Xamarin.iOS, you see the full range of the iOS SDKs that are accessible from C#. When you use either Xamarin.Android or Xamarin.iOS, you create separate user interfaces and use platform-specific code, but you can share your business logic and services.

With Xamarin.Forms, you can share the user interface code, and you can create the user interface with XAML code. However, contrary to the Universal Windows Platform where vector graphics are used to draw the elements, Xamarin.Forms renders the user interface using the native controls of every platform. Using the native controls has a big advantage as you get the look and performance of the native controls of every platform. There’s also a disadvantage, though. With Xamarin.Forms, you only get controls that can map to every platform. You don’t have controls that are available only on Android. You can implement a custom, platform-specific renderer to use platform-specific controls or features from platform controls that are not directly accessible from Xamarin.Forms.

> NOTE Do you remember Windows Forms? Windows Forms is a wrapper of the native Windows controls. Maybe the name Xamarin.Forms was chosen because it’s also a wrapper to native controls. Xamarin.Forms wraps the native controls on iOS, Android, and Windows.

# # TOOLS FOR XAMARIN DEVELOPMENT

When you’re create apps for Android and iOS, you need to know the versions of the platforms to support and the tools you need.

# # Android

When developing for Windows, you learned to specify the minimum and target version to develop your application for. This is very similar with Android. With Android, you have a version of Android with a code name that corresponds to a numbered API level.