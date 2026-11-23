create atomic, reusable UI elements made up of interacting subcontrols. You'll also learn how to create your own Views to implement creative new ways to display data and interact with users.

The individual elements of an Android user interface are arranged on screen by means of a variety of layout managers derived from ViewGroup. The correct use of layouts is essential for creating good interfaces; this chapter introduces several native layout classes and demonstrates how to use them and how to create your own.

With the range of Android devices rapidly increasing, the range of screen sizes and resolutions your app will be expected to run on has also increased. You'll learn how to create resolution-independent layouts and Drawables and the best practices for developing and testing your UIs so they look great on all host screens.

Android's application and context menu systems use a new approach, optimized for modern touch screen devices. As part of an examination of the Android UI model, this chapter ends with a look at how to create and use Activity and context menus.

# FUNDAMENTAL ANDROID UI DESIGN

User interface (UI) design, user experience (UX), human computer interaction (HCI), and usability are huge topics that aren't covered in great depth in this book. Nonetheless, it's important that you get them right when creating your user interfaces.

Android introduces some new terminology for familiar programming metaphors that will be explored in detail in the following sections:

+   > Views Views are the base class for all visual interface elements (commonly known as controls or widgets). All UI controls, including the layout classes, are derived from View.

+   > View Groups View Groups are extensions of the View class that can contain multiple child Views. Extend the ViewGroup class to create compound controls made up of interconnected child Views. The ViewGroup class is also extended to provide the layout managers that help you lay out controls within your Activities.

+   > Activities Activities, described in detail in the previous chapter, represent the window, or screen, being displayed. Activities are the Android equivalent of Forms. To display a user interface you assign a View (usually a layout) to an Activity.

Android provides several common UI controls, widgets, and layout managers.

For most graphical applications it's likely that you'll need to extend and modify these standard Views — or create composite or entirely new Views — to provide your own user experience.

# INTRODUCING VIEWS

As described earlier, all visual components in Android descend from the View class and are referred to generically as Views. You'll often see Views referred to as controls or widgets (not to be confused with