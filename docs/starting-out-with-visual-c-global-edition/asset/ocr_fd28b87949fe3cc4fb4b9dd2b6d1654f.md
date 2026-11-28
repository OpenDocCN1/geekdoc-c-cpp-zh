click and drag the bounding box to resize the control. Figure 2-53 shows an example. In the figure, the Label control has been resized so it is much larger than the text it displays.

# Figure 2-53 Label control with AutoSize set to False

![](bbox=[0.39, 0.16, 0.66, 0.27])

> NOTE: When a Label control's AutoSize property is set to True, the label's text will always appear on one line. When the AutoSize property is set to False, the label's text will wrap across multiple lines if it too long to fit on one line.

# The TextAlign Property

When you set a Label control's AutoSize property to False and then manually resize the control, it sometimes becomes necessary to change the way the label's text is aligned. By default, a label's text is aligned with the top and left edges of the label's bounding box. For example, look at the label shown in Figure 2-53. Notice how text is positioned in the label's upper-left corner.

What if we want the text to be aligned differently within the label? For example, what if we want the text to be centered in the label or positioned in the lower-right corner? We can change the text's alignment in the label with the TextAlign property. The TextAlign property may be set to any of the following values: TopLeft, TopCenter, TopRight, MiddleLeft, MiddleCenter, MiddleRight, BottomLeft, BottomCenter, or BottomRight. Figure 2-54 shows nine Label controls, each with a different TextAlign value.

# Figure 2-54 Text alignments

![](bbox=[0.33, 0.62, 0.72, 0.76])

To change the TextAlign property, select it in the Properties window and then click the down-arrow button (v) that appears next to its value. This causes a dialog box with nine buttons, as shown in the left image in Figure 2-55, to appear. As shown in the right image in the figure, the nine buttons represent the valid settings of the TextAlign property.

# Using Code to Display Output in a Label Control

In addition to displaying unchanging text on a form, Label controls are also useful for displaying output while an application is running. For example, suppose you are creating an application that performs a calculation and you want to display the result of the