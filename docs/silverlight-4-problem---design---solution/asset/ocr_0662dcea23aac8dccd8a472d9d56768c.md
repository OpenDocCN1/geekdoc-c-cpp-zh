user is finished entering the food and nutrient details, you will need to handle the EditEnded event of the DataForm with the following code:

```
private void CustomFoodForm_EditEnded(object sender, DataFormEditEndedEventArgs e)
{
    if (e.EditAction == DataFormEditAction.Cancel && CustomFoodCanceled != null)
        CustomFoodCanceled(this, null);
    else
    {
        if (CustomFoodForm.ValidateItem())
        {
            // If validation succeeds then add the food to the database
            foodContext.Foods.Add(CustomFoodForm.CurrentItem as
                FitnessTrackerPlus.Web.Data.Food);
            foodContext.SubmitChanges((FoodSubmitted) =>
            {
                if ((!FoodSubmitted.HasError && CustomFoodCreated != null))
                    CustomFoodCreated(this, new
                    CustomFoodCreatedEventArgs(CustomFoodForm.CurrentItem as
                    FitnessTrackerPlus.Web.Data.Food));
            }, null);
        }
    }
}
```

Code snippet CustomFood.xaml.cs

There isn't really much to this code. You first need to ensure that when the event handler is reached it's not because the user decided to cancel the edit operation. Next, you should perform a call to ValidateItem that tells the DataForm to perform validation against the custom food object using the validation attributes set in the metadata file. Finally, you should add the new custom food to the Foods entity list; a call to SubmitChanges ensures that the new food object is stored in the database. Once this operation is complete, however, you should also assume that your users expect that a corresponding food log entry is created in this same operation. After all, the only reason they're creating the custom food is to add a new food log entry. For this reason, you need to create a new custom event that fires from the CustomFood class and signifies the custom food creation is complete and the parent control can safely create a new FoodLogEntry item using the new custom food information. This is done by firing a CustomFoodCreated event to the parent control.

Creating the custom event and associated delegate is simple enough. First you add a public event and delegate signature to the CustomFood class like this:

```
public delegate void CustomFoodCreatedEventHandler(object sender,
    CustomFoodCreatedEventArgs e);
public event CustomFoodCreatedEventHandler CustomFoodCreated;
```

Code snippet CustomFood.xaml.cs