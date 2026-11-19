| Attribute Name (all begin with android:) | Applies to | Description | Value |
| :--- | :--- | :--- | :--- |
| weightSum | Parent View | The sum of all child control weights. | A number that defines the sum of all child control weights. Default is 1. |
| layout_gravity | Child View | The gravity for a specific child View. Used for positioning of views. | One or more constants separated by "|". The constants available are top, bottom, left, right, center_vertical, fill_vertical, center_horizontal, fill_horizontal, center_vertical, fill_vertical, clip_horizontal, start, and end. |
| layout_weight | Child View | The weight for a specific child View. Used to provide the ratio of screen space used within the parent control. | The sum of values across all child views in a parent View must equal the weightSum attribute of the parent LinearLayout control. For example, one child control might have a value of .3 and another a value of .7. |

**Note**

The v7 appcompat library provides a LinearLayoutCompat class that provides backward-compatible LinearLayout capabilities found in more recent API versions, making the features available all the way back to API Level 7. You can learn more about the class here: http://d.android.com/reference/android/support/v7/widget/LinearLayoutCompat.html.

# Using RelativeLayout

The RelativeLayout view enables you to specify where the child View controls are in relation to each other. For instance, you can set a child view to be positioned “above” or “below” or “to the left of” or “to the right of” another View, referred to by its unique identifier. You can also align child controls relative to one another or to the parent layout edges. Combining RelativeLayout attributes can simplify the creation of interesting user interfaces without resorting to multiple layout groups to achieve a desired effect. Figure 8.3 shows where the Button controls are relative to each other.