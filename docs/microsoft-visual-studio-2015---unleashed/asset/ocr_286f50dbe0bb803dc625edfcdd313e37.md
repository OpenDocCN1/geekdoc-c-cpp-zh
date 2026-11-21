# Debugging the Visual Tree

Although the ability to replace portions of the visual tree via templates and styles is a powerful feature, it does come with a downside. Depending on the depth of the visual tree and the number of properties and attributes overridden at various levels by templates, it can become exponentially difficult to actually understand and debug issues that might arise somewhere within the tree.

Consider a template that overrides a few properties on a button and then a series of additional templates that override different properties on the base button and within the other templates themselves. Trying to unwind those dependencies by simply looking at the XAML can be difficult if not impossible. For instance, simply locating all the XAML can be a challenge because a template could live in a multitude of places within the project. Second, any errors within a given template may not produce a readily identifiable exception or stack trace that tells the whole story.

Enter the Live Visual Tree window, brand new with Visual Studio 2015. The Live Visual Tree, as its name implies, is a hierarchical view of the running XAML application and all its elements. The “live” moniker stems from the fact that it is reactive to changes within the visual tree as the application is running.

You access the Visual Tree window under the Debug, Windows menu. Figure 21.18 shows the visual tree associated with Listing 21.2. You will notice that the Live Visual Tree window provides information on every element within the visual tree, including child counts for each element. You can also click on any element and, when possible, the IDE will immediately navigate to the XAML that implements that element.

![](bbox=[0.18, 0.5, 0.68, 0.77])

FIGURE 21.18 The Live Visual Tree window.

If you right-click on an element and select Show Properties, you will see the Live Property Explorer. The Live Property Explorer works as a companion window to the Live Visual Tree. It provides current property information for any given element within the running application. This window has a few attributes that make it extremely useful for debugging a running WPF application. For one, it shows an element’s properties grouped on the scope in which they were set. This window also lets you change properties on an