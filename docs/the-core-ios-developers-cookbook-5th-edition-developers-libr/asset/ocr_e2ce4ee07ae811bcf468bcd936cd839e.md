# Assembling Views and Animations

The `UIView` class and its subclasses populate the iOS device screens. This chapter introduces views from the ground up. You’ll learn how to build, inspect, and break down view hierarchies and understand how views work together. You’ll discover the role geometry plays in creating and placing views in your interface, and you’ll read about animating views so they move and transform onscreen.

Chapter 5, “View Constraints,” introduces Auto Layout, a view layout system that leverages a declarative constraint-based model. In declarative programming, a developer describes to the SDK how an application or interface behaves, and the system expresses those rules at runtime. You describe your interface by using constraint rules. Constraints produce the geometry and layout of your views.

Whether you work with Auto Layout or not, understanding the foundational geometry of views is critical to building user interfaces.

# View Hierarchies

A tree-based hierarchy orders what you see on your iOS screen. Starting with the main window, views are laid out in a specifically hierarchical way. All views may have children, called subviews. Each view, including the window, owns an ordered list of these subviews. Views might own many subviews; they might own none. Your application determines how views are laid out and who owns whom.

Subviews display in order, always from back to front. This works something like a stack of animation cels—the transparent sheets used to create cartoons. Only the parts of the sheets that have been painted show through. The clear parts allow any visual elements behind the sheet to be seen. Views, too, can have clear and painted parts and can be layered to build a complex presentation.