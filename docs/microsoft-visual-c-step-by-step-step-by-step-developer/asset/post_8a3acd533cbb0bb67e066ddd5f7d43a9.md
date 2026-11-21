
```csharp
public bool IsSearching
{
    get => this.editMode == EditMode.Searching;
    private set
    {
        if (value)
        {
            this.editMode = EditMode.Searching;
        }
        this.OnPropertyChanged(nameof(IsBrowsing));
        this.OnPropertyChanged(nameof(IsSearching));
    }
}
```

- 5. After the IsSearching property, add the CanBrowse and CanSearch properties shown next. These properties check the mode of the ViewModel and whether the Customers collection is valid:

```csharp
public bool CanBrowse
{
    get => this.IsBrowsing &&
           this.client is not null;
}

private bool CanSearch
{
    get => this.IsSearching;
}
```

> Note Strictly speaking, the CanSearch property is redundant, as it simply returns the value returned by the IsSearching property. However, it’s good practice to keep properties in a ViewModel orthogonal, as it helps to make the intentions clearer when maintaining the code later.

- 6. In the ViewModel constructor, initialize the SearchCustomers, RunQuery, and CancelSearch commands. Search, View, and Cancel are methods that you’ll create next. Note that the commands are only enabled when the ViewModel is in the appropriate mode.

```csharp
public ViewModel()
{
    ...this.IsAtEnd = false;
    this.SearchCustomers = new Command(this.Search,
        () => this.CanBrowse);
    this.RunQuery = new Command(this.View,
        () => this.CanSearch);
    this.CancelSearch = new Command(this.Cancel,
        () => this.CanSearch);
    this.NextCustomer = new Command(this.Next,
        () => this.customers is not null && this.customers.Count > 1 && this.IsAtEnd);
    ...
}
```

- 7. Update the NextCustomer, PreviousCustomer, FirstCustomer, LastCustomer, MoreCustomers, and Reset commands so that they are enabled only when the ViewModel is in browse mode:

```csharp
this.NextCustomer = new Command(this.Next,
    () => this.CanBrowse &&
    this.customers is not null && this.customers.Count > 1 && this.IsAtEnd);
this.PreviousCustomer = new Command(this.Previous,
    () => this.CanBrowse &&
    this.customers is not null && this.customers.Count > 0 && this.IsAtStart);
this.FirstCustomer = new Command(this.First,
    () => this.CanBrowse &&
    this.customers is not null && this.customers.Count > 0 && this.IsAtStart);
this.LastCustomer = new Command(this.Last,
    () => this.CanBrowse &&
    this.customers is not null && this.customers.Count > 0 && this.IsAtEnd);
this.MoreCustomers = new Command(async () => await this.More(),
    () => this.CanBrowse && this.client is not null);
this.ResetCommand = new Command(async () =>
{
    this.customers = null!;
    await this.GetDataAsync(0, MainPage.BatchSize);
}, () => this.CanBrowse && this.client is not null);
```

- 8. Create the FindCustomersAsync method shown next. Add this method to the ViewModel class, after the constructor:

```csharp
public async Task FindCustomersAsync(Customer pattern)
{
    try
    {
        this.IsBusy = true;
        var response = await this.client.GetAsync(
            $"api/customers/find?title={pattern.Title ?? \"\"}" +
            $"&firstName={pattern.FirstName ?? \"\"}&lastName={pattern.LastName ?? \"\"}" +
            $"&email={pattern.EmailAddress ?? \"\"}&phone={pattern.Phone ?? \"\"}");
        if (response.IsSuccessStatusCode)
        {
            var customersJsonString = await response.Content.ReadAsStringAsync();
            customers = JsonSerializer.Deserialize<List<Customer>>(customersJsonString,
            options);
            this.First();
        }
        else
        {
            this.LastError = response.ReasonPhrase;
        }
    }
    catch (Exception e)
    {
        this.LastError = e.Message;
    }
    finally
    {
        this.OnPropertyChanged(nameof(CustomerListCount));
    }
}
```

This method is similar to the GetDataAsync method that you implemented previously. The main differences are as follows:

- This method takes a Customer object as its parameter. This object will contain the search criteria provided by the user.

- The code calls the GetAsync method of the HttpClient object to send a request to the /api/customers/find endpoint of the web service. The parameters passed to the request are retrieved from the Customer object. If any field is null, the wildcard character % is sent instead.

- 9. After the FindCustomersAsync method, define the Search method as follows:

```csharp
private void Search()
{
    Customer searchPattern = new Customer { CustomerID = 0 };
    this.customers.Insert(currentCustomer, searchPattern);
    this.IsSearching = true;
    this.OnPropertyChanged(nameof(Current));
}
```

This method creates a new Customer object and makes it the current customer in the Customers list before putting the ViewModel into search mode. This action causes the customer to be displayed on the page. The user can then provide values and populate the Customer object using the page.

- 10. Create the View method shown next, after the Search method:

```csharp
private void View()
{
    _ = FindCustomersAsync(Current);
    this.IsBrowsing = true;
    this.LastError = String.Empty;
}
```

This code calls the FindCustomersAsync method using the Customer object that the user has entered the search criteria in. The ViewModel is then placed back into browse mode to enable the user to view the results.

- 11. Add the Cancel method after the View method:

```csharp
private void Cancel()
{
    this.customers.Remove(this.Current);
    this.OnPropertyChanged(nameof(Current));
    this.IsBrowsing = true;
    this.LastError = String.Empty;
}
```

The Cancel method removes the Customer object being used to enter search criteria from the Customers collection and puts the ViewModel back into browse mode.

- 12. Rebuild the solution. It should compile without any errors or warnings.

The final stage is to update the user interface and add buttons to the app bar that switch between search and browse modes.

## To update the user interface

- 1. Open the MainPage.xaml file in the design view window, and move to the Page.TopAppBar control near the end of the page.

- 2. Add the AppBarButton controls and AppBarSeparator shown next to the start of the CommandBar control. The AppBarButton controls are connected to the Command objects in the ViewModel object.

```xml
<Page.TopAppBar>
<CommandBar>
<AppBarButton x:Name="searchCustomers" Icon="Find"
Label="Search" Command="{Binding Path=SearchCustomers}" />
<AppBarButton x:Name="runQuery" Icon="View"
Label="View Results" Command="{Binding Path=RunQuery}" />
<AppBarButton x:Name="cancelSearch" Icon="Cancel"
Label="Cancel" Command="{Binding Path=CancelSearch}" />
<AppBarSeparator />
<...>
</CommandBar>
</Page.TopAppBar>
```

- 3. On the Debug menu, select Start Debugging.

- 4. When the app starts, in the top app bar, select the Search button (the one with a magnifying-glass icon). Notice that all buttons apart from View Results and Cancel are disabled.

![](img/9e8943a8ec32fe260d556824a524bdf0_791_0.png)

- 5. In the First Name field, type o%. This pattern matches all customers that have the letter o as the second letter of their first name.

- 6. Tab to the Last Name field. Then, in the app bar, select the Search button. The query should return 136 rows. You can use the Next, Previous, First, and Last buttons to browse the matching customers.

![](img/9e8943a8ec32fe260d556824a524bdf0_792_0.png)

> Note It's important to tab away from the First Name field before selecting Search. If you don't leave the field, the page doesn't register the text as having been changed, and the query will perform a search for all records instead, returning 840 rows. There are ways around this feature, however. For example, you can capture each keystroke as it occurs in a field by using the TextChanging event. However, this technique is beyond the scope of this chapter.

- 7. Select Search again and enter search criteria into more than one field. When you select View Results, only records that match all the fields will be returned.

- 8. Select Search once more, and then select Cancel. The page should return to browse mode.

- 9. When you've finished, close the app and return to Visual Studio.

## Inserting, updating, and deleting data through a REST web service

In addition to giving users the ability to query and display data, many apps enable users to insert, update, and delete information. The ASP.NET web API implements a model that supports these operations through the use of HTTP PUT, POST, and DELETE requests. Conventionally, a PUT request
