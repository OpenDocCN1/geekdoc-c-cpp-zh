+   4. If you click the button more than once in the current project, the ListBox list is appended rather than replaced. To remedy the problem, dismiss the Form and return to the code. Add the following statement near the beginning of the recordsButton_Click() method, before any items are added to the inexpensiveCarsBox:
+   
+   inexpensiveCarsBox.Items.Clear();

+   5. Save and run the application again. If you enter different values and click the Button multiple times, now the list of cars is replaced with each new selection.

+   6. Dismiss the Form and run the application again, entering a low value such as $3500 for the maximum price in the search. When you click the Button, the ListBox is empty, as it should be, because no cars in the table are priced below that value. However, providing no feedback can confuse or frustrate a user, who might think the application is not working properly. To remedy the problem, you can add a message that appears when no cars meet the search criteria. Just before the closing curly brace of the recordsButton_Click() method, add the following:
+   
+   if (inexpensiveCars.Count() == 0)
+   {
+       inexpensiveCarsBox.Items.Add("Sorry - there are no cars");
+       inexpensiveCarsBox.Items.Add("less than or equal to $" + highprice);
+   }

This code uses the Count() aggregate operator to determine the number of records in the inexpensiveCars collection. When the count is 0, the user sees an appropriate message.

+   7. Save and execute the program. When the entered price is too low, the user sees a message confirming that the program works, but that no records meet the search criterion. See Figure 14-44.

![](bbox=[0.63, 0.55, 0.98, 0.86])

Figure 14-44 Output of AccessCars application when no cars meet the selection criterion