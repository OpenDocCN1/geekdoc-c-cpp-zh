# UISEGMENTEDCONTROL

The UISegmentedControl provides a compact, persistent grouping of buttons that switch between views. According to the mobile HIG, segmented controls should provide feedback to users by swapping views or otherwise appropriately updating the UI. The feedback should be immediate, avoiding animation effects. That being said, it is, however, conceivable that you could use segmented controls for more complex view management. It displays an element that comprises multiple segments, each of which functions as a discrete button. Each segment can display either text or an image, but not both. UISegmentedControl ensures that the width of each segment is proportional, based on the total number of segments, unless you set a specific width.

+   > NumberOfSegments: This is a read-only property from inside code; but using Interface Builder you can use it to set the number of segments you want to display.

+   > ControlStyle: Use the UISegmentedControlStyle enum to choose Plain, Bordered, or Bar.

Figure 3-13 shows the UISegmentedControl options in Interface Builder.

![](bbox=[0.14, 0.41, 0.37, 0.89])

![](bbox=[0.4, 0.41, 0.63, 0.89])

![](bbox=[0.66, 0.41, 0.9, 0.89])

FIGURE 3-11

FIGURE 3-12

FIGURE 3-13