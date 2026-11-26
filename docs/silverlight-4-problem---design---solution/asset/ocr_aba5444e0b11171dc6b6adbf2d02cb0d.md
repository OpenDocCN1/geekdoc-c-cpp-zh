Loading the food log entries from the WCF RIA service requires creating a new instance of the FoodContext object and calling its LoadMethod. The FoodLogGrid only needs to have its ItemSource property set to the FoodLogEntries EntityList. Once the operation is complete, the DataGrid will refresh with the latest results. As you can see, you are displaying the ProgressBar before the asynchronous operation is started and hiding it when all of the data is loaded. This will be a common technique used throughout the code behind for all of the data entry pages.

In order for users to start entering foods in the food log, you need to hook up some important event handlers for the AutoCompleteBox. You will need handlers for the ItemFilter, Populating, DropDownOpened, GotFocus, SelectionChanged, and TextChanged events, as shown here:

![](bbox=[0.02, 0.28, 0.07, 0.36])

```
AutoComplete.ItemFilter += (se, evt) => ( return true; );
AutoComplete.Populating += new
PopulatingEventHandler(AutoComplete_Populating);
AutoComplete.DropDownOpened += (se, ev) =>
SearchingText.Visibility = Visibility.Collapsed; );
AutoComplete.GotFocus += (se, ev) => AutoComplete.Text = "";
AutoComplete.SelectionChanged += (se, ev) =>
{
if (AutoComplete.SelectedItem == null)
CreateFoodLogEntry(AutoComplete.SelectedItem as
FitnessTrackerPlus.Web.Data.Food);
SearchingText.Visibility = Visibility.Collapsed;
};
AutoComplete.TextChanged += (se, ev) =>
{
if (String.IsNullOrEmpty(AutoComplete.Text))
SearchingText.Visibility = Visibility.Collapsed;
else
SearchingText.Text = "Searching Foods...";
SearchingText.Visibility = Visibility.Visible;
};
```

```
private void AutoComplete_Populating(object sender, PopulatingEventArgs e)
{
// Search for matching foods and make sure that the ServingSize
// information is returned
FoodContext autocompleteContext = new FoodContext();
AutoComplete.ItemsSource = autocompleteContext.Foods;
autocompleteContext.Load<FitnessTrackerPlus.Web.Data.Food>(
autocompleteContext.SearchFoodsQuery(Globals.CurrentUser.Id,
Globals.MaxAutoCompleteResults, AutoComplete.Text, true),
System.Windows.Ria.LoadBehavior.RefreshCurrent,
(foodsLoaded) =>
{
```