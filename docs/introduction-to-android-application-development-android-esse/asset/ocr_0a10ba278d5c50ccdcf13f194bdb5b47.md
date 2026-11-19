When designing your screen maps, here are a few things you should be aware of:

+   A screen does not necessarily mean you need an Activity. Instead, consider reusable fragments for displaying like content.

+   Group content fragments together when in a multipane layout, but use them separately when in a single-pane layout.

+   When possible, use one or more of the navigation design patterns that are commonly recommended for use in Android applications. We talk more about navigation techniques and design patterns in Chapter 10, “Architecting with Patterns.”

**Tip**
To learn more about creating screen maps and planning your application’s navigation, please read the Android documentation found here: http://d.android.com/training/design-navigation/index.html.

# Communicating Your Application's Identity

To set your application apart from other applications, you should think about the identity that you would like users to associate with your product. Some of the most common ways to communicate identity are as follows:

+   Develop consistent style guidelines and follow those guidelines throughout your application. To jump start this process, you should take a look at the material design specification here: http://www.google.com/design/spec/material-design/introduction.html.

+   Choose a specific color palette and theme for your application. Use colors to establish uniformity or contrast among the different visual elements of your user interface. Style the various UI components such as the status bar, app bar, menus, action icons, views, layouts, and various other components to help make your application’s brand stand out. The material design documentation provides an amazing visual color palette to simplify the process of choosing bold colors that work well in harmony with each other. You can find the color palette here: http://www.google.com/design/spec/style/color.html#color-palette.

+   Create a unique application launcher icon that your users will remember. Try to associate the purpose of your application with the design of your icon. In addition, any other icons that you create should instantly communicate to users what the icon means.

+   Use your application logo rather than your application icon when portraying your brand to users. Prior to API 21, it was recommended that you display the application icon and title on the app bar. As of API 21, using an icon and a title is discouraged, so you should consider using your brand’s logo elsewhere in the application.