TextBlock) form branches. You might imagine that the values of the font properties and Foreground property defined on the Page are propagated down through the visual tree from parent to child. This is true except for a little peculiarity: These properties don't exist in Grid. These properties are defined by TextBlock and separately defined by Control, which means that the properties manage to propagate from the Page to the TextBlock despite an intervening element that has very different DNA.

If you begin examining the documentation of these properties in the TextBlock or Page class, you'll discover that they seem to appear twice under somewhat different names. In the documentation of TextBlock you'll see a FontSize property of type double:

```
public double FontSize { get; set; }
```

You'll also see a property named FontSizeProperty of type DependencyProperty:

```
public static DependencyProperty FontSizeProperty { get; }
```

Notice that this FontSizeProperty property is get-only and static as well.

FontSizeProperty is of type DependencyProperty, and a class with a similar name—DependencyObject—has a very prominent place in the class hierarchy I just showed you. These two types are related: A class that derives from DependencyObject often declares static get-only properties of type DependencyProperty. Both DependencyObject and DependencyProperty are defined in the Windows.UI.Xaml namespace, suggesting how fundamental they are to the whole system.

In a Metro style application, properties can be set in a variety of ways. For example, you've already seen that properties can be set directly on an object or inherited through the visual tree. As you'll see in Chapter 2, properties might also be set by a Style definition. In a future chapter you'll see properties set from animations. The DependencyObject and DependencyProperty classes are part of a system that help maintain order in such an environment by establishing priorities for the different ways in which the property might be set. I don't want to go too deeply into the mechanism just yet; it's something you'll experience more intimately when you begin defining your own controls.

The FontSize property is sometimes said to be "backed by" the dependency property named FontSizeProperty. But sometimes a semantic shortcut is used and FontSize itself is referred to as a dependency property. Usually this is not confusing.

Many of the properties defined are UIElement and its descendent classes are dependency properties, but only a few of these properties are propagated through the visual tree. Foreground and all the font-related properties are, as well as a few others that I'll be sure to call your attention to as we encounter them. Dependency properties also have an intrinsic default value. If you remove all the TextBlock and Page attributes except Text, you'll get white text displayed with an 11-pixel system font in the upper-left corner of the page.

The FontSize property is in units of pixels and refers to the design height of a font. This design height includes space for descenders and diacritical marks. As you might know, font sizes are often specified in points, which in electronic typography are units of 1/72 inch. The equivalence between pixels and points requires knowing the resolution of the video display in dots-per-inch (DPI). Without