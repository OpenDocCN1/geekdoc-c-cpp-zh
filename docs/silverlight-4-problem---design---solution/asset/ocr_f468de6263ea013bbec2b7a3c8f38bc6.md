```
if (!FoodsLoaded.HasError)
{
    AutoComplete.PopulateComplete();
    if (FoodsLoaded.TotalEntityCount == 0)
        SearchingText.Text = "No foods found";
}, null);
e.Cancel = true;
}
```

# Code snippet FoodLog.xaml.cs

The AutoComplete_Populating event handler is responsible for calling the SearchFoods operation on the server, and it will simply load all returned foods into the Food EntityList. When the operation completes, you need to call PopulateComplete to let the AutoCompleteBox know that you are finished populating the ItemsSource with data. If there are no foods returned, you should let the user know using the adjacent TextBlock. The adjacent TextBlock will remain hidden until the TextChanged event is triggered, which occurs as soon as the user starts typing in the control. When the asynchronous loading of the control is complete, the DropDownOpened event is triggered causing the textBlock to become hidden again. After the DropDownOpened event is fired, the user can now make a food selection from the list of results. After the selection is made, the SelectionChanged event is fired and a new food log entry is created using the selected food and default serving information. Here is the code that is responsible for creating the new food log entry:

![](bbox=[0.08, 0.53, 0.15, 0.63])

```
private void CreateFoodLogEntry(FitnessTrackerPlus.Web.Data.Food food)
{
    FoodLogEntry entry = new FoodLogEntry();
    ProgressBar.Visibility = Visibility.Visible;
    // Setup new food log entry with selected date, food and current user
    entry.food_id = food.id;
    entry.entry_date = Globals.SelectedDate;
    entry.user_id = Globals.CurrentUserId;
    entry.servings = 1;
    entry.Food = food;
    context.FoodLogEntries.Add(entry);
    context.SubmitChanges((ChangesSubmitted) => { ProgressBar.Visibility =
    Visibility.Collapsed; }, null);
}
```

# Code snippet FoodLog.xaml.cs

Creating the new entry is as simple as adding a new FoodLogEntry object to the FoodLogEntries EntityList on the DomainContext object and calling SubmitChanges. When the operation completes, the new entry will automatically appear in the DataGrid. Can't get much easier than that! After the entry is created and the DropDownBox is once again collapsed, you will still see the search