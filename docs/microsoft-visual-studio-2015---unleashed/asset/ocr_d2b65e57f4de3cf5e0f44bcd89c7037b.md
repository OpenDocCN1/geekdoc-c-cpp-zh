```
this.MealInstance.Parties =
    this.MealInstance.Parties + 1;
}

private void GridViewMeals_Tapped(object sender,
    TappedRoutedEventArgs e)
{
    //Cast selected item to Meal.
    Meal MealInstance =
        (Meal)GridViewMeals.SelectedItem;
    this.DetailsPaneBorder.DataContext =
        MealInstance;
}
}
}
```