+   Search Bar (UISearchBar): The Search Bar control is a text field with round edges and a search icon. Its UI look is designed to show the user that the field will be used for searching.

+   Search Bar and Search Display Controller (UISearchDisplayController): The Search Bar and Search Display Controllers are the Search Bar control, Bookmark button, Cancel button, and a Table View that displays the results of a search.

+   Navigation Bar (UINavigationBar): The Navigation Bar is a UI control that supports navigation of content in a hierarchical way.

+   Navigation Item (UINavigationItem): The Navigation Item control contains information about a navigation item contained within a Navigation Bar.

+   Toolbar (UIToolbar): The Toolbar control displays a toolbar at the bottom of the screen. It supports toolbar items within the toolbar.

+   Bar Button Item (UIBarButtonItem): The Bar Button Item control represents an item within a Toolbar control or Navigation Bar.

+   Flexible Space Bar Button (UIBarButtonItem): The Flexible Space Bar Button control represents the amount of space within a toolbar.

+   Tab Bar (UITabBar): The Tab Bar control allows for a tab bar to be displayed at the bottom of the screen. The Tab Bar control allows for the selection of tab bar items.

+   Tab Bar Item (UITabBarItem): The Tab Bar Item control is an item within a Tab Bar control.

# Setting Up Outlets

To enable the use of the controls you have dropped onto Interface Builder view, you need to create an outlet for each control. In MonoTouch, outlets are instance variables on the class you assign a control to that you define within Interface Builder. The instance variable gives you programmatic access to the control. To demonstrate this, you are going to use an iPhone Window-based project and open the MainWindow.xib file in Interface Builder.

> Most of the time you will not want to use controls directly on a window, but rather you use a view added as a sub-view to the window to hook up your controls. This is because in a real application you will be just using the window to add views to and not to display controls.

+   1. To start off, drag a Rounded Rect Button from the Library Objects tab onto your window. You can set the text of the button by double-clicking the middle of the button and typing in the text. You should have something that looks like Figure 2-6.

+   2. Even though the button control is on your window, you can’t use this control in code without creating an outlet for it. In the library, select the Classes tab and then select AppDelegate (this is the class that you want to have access to your newly created button).