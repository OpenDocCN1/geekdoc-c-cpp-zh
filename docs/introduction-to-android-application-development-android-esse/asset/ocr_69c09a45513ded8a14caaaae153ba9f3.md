to display. To use a RecyclerView, you need to add the v7 recyclerview library to your project. We talk more about RecyclerView in Chapter 12, “Embracing Material Design.”

+   **CardView:** A CardView is a FrameLayout container that allows you to apply rounded corners and shadows. To use a CardView, you need to add the v7 cardview library to your project. We talk more about CardView in Chapter 12, “Embracing Material Design.”

+   **ViewPager:** A ViewPager is a useful View container for when your application has many different pages of data and you need to support swiping left and right through that data. To use a ViewPager, you must create a PagerAdapter that provides the data for the ViewPager. Fragments are typically used for paging data with View Pager.

+   **DrawerLayout:** A layout pattern that has been embraced by the Android team is the DrawerLayout. This layout is especially useful for providing a list of navigation items that are hidden off the screen but presented when users swipe from the left or the right, or when they press the home button from the action bar if the DrawerLayout resides to the left. DrawerLayout should really be used only for navigation and only when there are more than three top-level views within your application. To use the DrawerLayout, you must add the v4 support library to your project.

# Summary

The Android SDK provides a number of powerful methods for designing usable and great-looking screens. This chapter introduced you to many of them. You first learned about some of the Android layout controls that can manage the placement of your controls on the screen. LinearLayout and RelativeLayout are two of the most common, but others such as FrameLayout, GridLayout, and TableLayout provide great flexibility for your layouts. In many cases, these layout controls enable you to have a single screen design that works on most screen sizes and aspect ratios.

You then learned about other objects that contain views and how to group or place them on the screen in a particular way. These included a variety of different controls for placing data on the screen in a readable and browsable way. In addition, you learned how to use ListView and GridView as data-driven containers for displaying repetitive content. You now have all the tools you need to develop applications with usable and exciting user interfaces.

# Quiz Questions

+   1. True or false: LinearLayout, FrameLayout, TableLayout, RelativeLayout, and GridLayout refer to a set of ViewControl classes.

+   2. True or false: A LinearLayout is used for showing each child View either in a single column or in a single row.