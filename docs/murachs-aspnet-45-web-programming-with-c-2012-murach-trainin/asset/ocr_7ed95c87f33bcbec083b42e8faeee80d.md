# The Views subdirectory and the Add View dialog box

![](bbox=[0.153, 0.108, 0.765, 0.475])

# How to add a view to an application

+   - Right-click an action method in a controller, like the Index method in the previous figure, and select Add View.
+   - In the Add View dialog box, make sure that the view name matches the action method name, and that the Use a Layout or Master Page option is checked.
+   - If you want to create a strongly-typed view, check that option and select an object from the drop-down list. If the object you want isn't there, click Cancel, build the application using the BUILD->Build Solution command, and try again.
+   - Click Add. Then, Visual Studio will create a new view and place it in a subfolder of the Views folder that has the same name as the controller name.

# Description

+   - You'll need to create a view for each controller action method that calls the View method. If you name the view correctly and put it in the right spot, the MVC framework will automatically hook it up to the action method. If you use the procedure above to create the view, Visual Studio takes care of this for you.
+   - The Scaffold template option in the AddView dialog box is a way to let Visual Studio create pre-designed views for specific purposes, like views that list items. This chapter doesn't cover the scaffolding options, but they're something you might want to experiment with.