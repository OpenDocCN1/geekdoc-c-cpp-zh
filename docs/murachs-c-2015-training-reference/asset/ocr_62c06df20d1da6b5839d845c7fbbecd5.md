# How to use Tab Order view to set the tab order

In chapter 2, you learned how to use the TabIndex property to change the tab order of the controls on a form. An easier way to change the tab order, though, is to use Tab Order view. This view is illustrated in figure 10-5.

When you display a form in Tab Order view, an index value is displayed at the left of each control that indicates the control's position in the tab order. Notice that the index values of the two radio button controls indicate their position in the tab order relative to the group box that contains them.

To change the tab order, you click on each control in the appropriate sequence. Then, the controls are given an index value that starts with zero and increases by one for each control you click. You can also click on the same control more than once. Then, the index value for that control is increased by one each time you click on it.

As you click on each control, the index values are displayed as shown in the second form in this figure. Here, I clicked on the list box, followed by the text box, followed by the two combo boxes, followed by the check box, followed by the two buttons and then the group box. That way, when the form is first displayed, the focus will be on the list box. Then, when the user presses the Tab key, the focus will move through the controls in sequence.

Notice that when I selected the group box control, the main indexes of the radio buttons within this control changed too so they're the same as the group box. However, the sub index of each radio button didn't change. In other words, the indexes of the radio buttons relative to each other remained the same. If you wanted to change these indexes, though, you could do that by clicking on them just like any other control.

Also notice in the second form that I didn't set the tab index for any of the labels. In most cases, it isn't necessary to change the tab order of controls that can't receive the focus. One case where you will want to include a label control explicitly in the tab order is if it defines an access key. In that case, you'll want to position it in the tab order just before the control it identifies. Then, if the user presses the access key for that control, the focus will move to the control it identifies since it's next in the tab order.