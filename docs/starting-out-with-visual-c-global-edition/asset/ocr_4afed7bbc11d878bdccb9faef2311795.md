```
21     // Return
22     // return position;
23
24 }
25
26     private void okButton_Click(object sender, EventArgs e)
27     {
28         string selection; // To hold the user's selection
29
30         // Create an array with the colony names.
31         string[] colonies = { "Delaware", "Pennsylvania", "New Jersey",
32             "Georgia", "Connecticut", "Massachusetts",
33             "Maryland", "South Carolina", "New Hampshire",
34             "Virginia", "New York", "North Carolina",
35             "Rhode Island" };
36
37         if (selectionListBox.SelectedIndex != -1)
38         {
39             // Get the selected item.
40             selection = selectionListBox.SelectedItem.ToString();
41
42             // Determine if the item is in the array.
43             if (SequentialSearch(colonies, selection) != -1)
44             {
45                 MessageBox.Show("Yes, that was one of the colonies.");
46             }
47             else
48             {
49                 MessageBox.Show("No, that was not one of the colonies.");
50             }
51         }
52     }
```

The SequentialSearch method, which begins in line 4, searches a string array for a specified value. It accepts a string array and a string search value as arguments. If the search value is found in the array, the method returns the value’s subscript. If the search value is not found in the array, the method returns -1. Let’s take a closer look at the method:

+   • Line 6 declares a bool variable named found. The found variable is used as a flag. Setting found to false indicates that the search value has not been found. Setting found to true indicates that the search value has been found. Notice that found is initialized with false.
+   • Line 7 declares an int variable named index that will be used to step through the elements of the array. Notice that index is initialized with the value 0.
+   • Line 8 declares an int variable named position. If the search value is found in the array, we save its subscript in the position variable. Notice that the position variable is initialized with the value -1.
+   • The while loop that begins in line 11 searches the array for the specified value. It iterates as long as found is not true and index is less than the array’s length.
+   • The if statement in line 13 determines whether sarray[index] is equal to value. If this is true, then the search value has been found in the array. In that case, line 15 sets found to true, and line 16 assigns index to position.
+   • Line 19 increments index.
+   • When the loop finishes, line 23 returns the value of the position variable. If the search value was found in the array, the position variable will contain the value’s subscript. If the search value was not found in the array, the position variable will still be set to -1.