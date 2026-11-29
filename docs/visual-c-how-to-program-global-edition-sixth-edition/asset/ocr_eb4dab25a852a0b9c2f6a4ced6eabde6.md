![](bbox=[0.16, 0.12, 0.79, 0.36])

# Fig. 15.18 | Program that adds, removes and clears ListBox items. (Part 3 of 3).

The ClearButton_Click event handler (lines 37–40) calls method Clear of the Items collection (line 39). This removes all the entries in displayListBox. Finally, event handler exitButton_Click (lines 43–46) terminates the app by calling method Application.Exit (line 45).

# 15.7 CheckedListBox Control

The CheckedListBox control derives from ListBox and displays a CheckBox with each item. Items can be added via methods Add and AddRange or through the String Collection Editor. CheckedListBoxes allow multiple items to be checked, but item selection is more restrictive. The only values for the SelectionMode property are None and One. One allows a single selection, whereas None allows no selections. Because an item must be selected to be checked, you must set the SelectionMode to be One if you wish to allow users to check items. Thus, toggling property SelectionMode between One and None effectively switches between enabling and disabling the user's ability to check list items. Common properties, a method and an event of CheckedListBoxes appear in Fig. 15.19.

> **Common Programming Error 15.1**
> The IDE displays an error message if you attempt to set the SelectionMode property to Multiple or Single or NotExtended in the Properties window of a CheckedListBox. If this value is set programmatically, a runtime error occurs.

Event ItemCheck occurs whenever a user checks or unchecks a CheckedListBox item. Event-argument properties CurrentValue and NewValue return CheckState values for the current and new state of the item, respectively. A comparison of these values allows you to determine whether the CheckedListBox item was checked or unchecked. The CheckedListBox control retains the SelectedItems and SelectedIndices properties (it inherits them from class ListBox). However, it also includes properties CheckedItems and CheckedIndices, which return information about the checked items and indices.