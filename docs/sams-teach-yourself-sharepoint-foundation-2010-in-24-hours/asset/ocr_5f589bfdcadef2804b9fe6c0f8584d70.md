Before you scroll down, remove the tick for Company. If we leave it there, we'll have a view called HP in which only items where Company=HP are listed, and we'll have a column called Company, which for all rows will contain HP That's pointless!

+   2. Name this view HP. Then scroll down and complete the Sort and Filter fields (see Figure 8.9).

![](bbox=[0.195, 0.265, 0.715, 0.595])

FIGURE 8.9 Setting sorting and filtering for a view

+   3. Click OK and repeat the whole thing for IBM, MS, and Oracle. You can speed things up by selecting the option to Start From an Existing View and always use the HP view as a model for your other views.

If you do this for fields/columns where the names are long, enter the name in the View Name field (make sure it is exactly the same name you had in the Choice field) and copy (Ctrl-C) this name and paste it (Ctrl-V) in the Filter field. I often play it even safer by opening the list in a second browser and then going to Document Settings and the Choice field. That way, I can copy the exact value and then paste this value into first the Name row and then into the Filter row.

# Creating a Grouped View

Next, let's create a view that could be used if you want to split a single report into HP, IBM, MS, and Oracle sections:

+   1. Choose Library > Library Settings > Create View > Standard View. This time call it Grouped By Company. Remove the tick for Company and sort the view by name.