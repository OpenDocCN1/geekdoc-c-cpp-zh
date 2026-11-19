ViewGroup subclasses are broken down into two categories:

+   - Layout classes
+   - View container controls

# ## Using ViewGroup Subclasses for Layout Design

Many of the most important subclasses of ViewGroup used for screen design end with "Layout." For example, the most common layout classes are LinearLayout, RelativeLayout, TableLayout, FrameLayout, and GridLayout. You can use each of these classes to position other View controls on the screen in different ways. For example, we’ve been using the LinearLayout to arrange various TextView and EditText controls on the screen in a single vertical column. Users do not generally interact with the layouts directly. Instead, they interact with the View controls they contain.

# ## Using ViewGroup Subclasses as View Containers

The second category of ViewGroup subclasses is the indirect "subclasses"—some formal and some informal. These special View controls act as View containers like Layout objects do, but they also provide some kind of active functionality that enables users to interact with them like other controls. Unfortunately, these classes are not known by any handy names; instead, they are named for the kind of functionality they provide.

Some of the classes that fall into this category include RecyclerView, GridView, ImageSwitcher, ScrollView, and ListView. It can be helpful to consider these objects as different kinds of View browsers, or container classes. The ListView and RecyclerView display each View control as a list item, and the user can browse the individual controls using vertical scrolling capability.

# ## Using Built-in Layout Classes

We have talked a lot about the LinearLayout layout, but there are several other types of layouts. Each layout has a different purpose and order in which it displays its child View controls on the screen. Layouts are derived from android.view.ViewGroup.

The types of layouts built into the Android SDK framework include the following:

+   - LinearLayout
+   - RelativeLayout
+   - FrameLayout
+   - TableLayout
+   - GridLayout

> **Tip**
> Many of the code examples provided in this section are taken from the SimpleLayout application. The source code for the SimpleLayout application is provided for download on the book’s website.