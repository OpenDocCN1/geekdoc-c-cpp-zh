# Understanding How Resources Are Resolved

The Android platform has a very robust mechanism for loading the appropriate resources at runtime. You can organize Android project resources based on more than a dozen different criteria. It can be useful to think of the resources stored in the directory hierarchy discussed in this chapter as the application’s default resources. Under certain conditions, you can also supply special versions of your resources to load instead of the defaults. These specialized resources are called alternative resources.

Two common reasons that developers use alternative resources are for internationalization and localization purposes, and to design an application that runs smoothly on different device screens and orientations. We focus on default resources in this chapter and discuss alternative resources in Chapter 13, “Designing Compatible Applications.”

Default and alternative resources are best illustrated by example. Let’s presume that we have a simple application with its requisite string, graphics, and layout resources. In this application, the resources are stored in the top-level resource directories (for example, res/values/strings.xml, res/drawable/mylogo.png, and res/layout/main.xml). No matter what Android device (huge hi-def screen, postage-stamp-size screen, portrait or landscape orientation, and so on) you run this application on, the same resource data is loaded and used. This application uses only default resources.

But what if we want our application to use different graphics sizes based on the screen density? What could we use alternative graphics resources to do this. For example, we could provide different logos for different device screen densities by providing many versions of mylogo.png:

+   - res/drawable-ldpi/mylogo.png (low-density screens)
+   - res/drawable-mdpi/mylogo.png (medium-density screens)
+   - res/drawable-hdpi/mylogo.png (high-density screens)
+   - res/drawable-xhdpi/mylogo.png (extra-high-density screens)
+   - res/drawable-xxhdpi/mylogo.png (extra-extra-high-density screens)
+   - res/drawable-xxxhdpi/mylogo.png (extra-extra-extra-high-density screens)
+   - res/drawable-nodpi/mylogo.png (do not scale for any screens)
+   - res/drawable-tvdi/mylogo.png (between medium-and high-density screens)

Let’s look at another example. Let’s say we find that the application would look much better if the layout were fully customized for portrait versus landscape orientation. We could change the layout, moving controls around, in order to achieve a more pleasant user experience and provide two layouts:

+   - res/layout-port/main.xml (layout loaded in portrait mode)
+   - res/layout-land/main.xml (layout loaded in landscape mode)

We are introducing the concept of alternative resources now because they are hard to avoid completely, but we will work primarily with default resources for most of this book, simply in order to focus on specific programming tasks without the clutter that results