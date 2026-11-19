![](bbox=[0.333, 0.098, 0.627, 0.493])

Figure 8.7 An example of multiple layouts used together.

# Using Container Control Classes

Layouts are not the only controls that can contain other View controls. Although layouts are useful for positioning other View controls on the screen, they aren’t interactive. Now let’s talk about the other kind of ViewGroup: the containers. These View controls encapsulate other, simpler View types and give the user the ability to interactively browse the child View controls in a standard fashion. Much like layouts, each of these controls has a special, well-defined purpose.

Some ViewGroup containers built into the Android SDK framework include

+   - Lists and grids
+   - ScrollView and HorizontalScrollView for scrolling
+   - ViewFlipper, ViewSwitcher, ImageSwitcher, and TextSwitcher for switching

**Tip**

Many of the code examples provided in this chapter are taken from the AdvancedLayouts application. The source code for the AdvancedLayouts application is provided for download on the book’s website.