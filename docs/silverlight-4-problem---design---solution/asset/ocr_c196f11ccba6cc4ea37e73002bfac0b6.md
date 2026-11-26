```
public Food Food;
public int food_id;
public int id;
public double servings;
public int user_id;
} }
```

# Code snippet FoodService.metadata.cs

It is important to note that regardless of the DataLoadOptions assigned, the WCF RIA Services runtime will return only associated entities that are marked with the [Include] attribute. In other words, both steps are required to get this working properly.

After modifying the query method for food log entry retrieval, you need to look at the business logic required for the AutoCompleteBox. As users type the first few letters of a food, you want to search the database and return a list of appropriate matches. You will need a custom query method that performs this search. The following SearchFood method will query the database for any Food object whose food_name property Contains the search text.

![](bbox=[0.03, 0.53, 0.1, 0.58])

```
[Query]
public IQueryable<Food> SearchFoods(int user_id, int max_results,
string searchText, bool loadServingSizes)
{
    var foods = (from c in this.DataContext.Foods
                where c.name.ToLower().Contains(searchText.ToLower()) &&
                (c.user_id == 1 || c.user_id == user_id)
                select c).Take<Food>(max_results);
    return foods;
}
```

# Code snippet FoodService.cs

Because the method does not follow the WCF RIA Services naming convention guidelines for query methods, you need to add the [Query] attribute above the method declaration in order for it to be exposed to the client. There are also several parameters to the method that should be explained. You want to search for both default foods and custom foods created by the user so you will need to know the user_id of the currently logged in user and make use of that in the LINQ query. You also don't want to return thousands of results, so the max_results parameter takes care of limiting the result set.

The final area of custom business logic that you should be aware of is the method used by the GlobalCalendar for styling valid log entry dates. The GetLogEntryDates method looks for any dates that contain log entries and returns a unique list of those dates to the GlobalCalendar. Because you aren't returning any actual entity data, you need to decorate this with the [Invoke]