Initially, the app is used to browse data. I'll call this *browse mode*. However, QBF requires you to put the app into another mode, which, for the sake of argument, I'll refer to as *search mode*. In this mode, the page is cleared of data, and the user is expected to enter the values that indicate the search criteria. For example, the user might enter 0% into the FirstName field on the page. When the user finishes entering the search criteria, the application can call the api/customers/find endpoint in the web service to retrieve a list of matching customers that the customer can then browse.

To support searching, you need to add properties that indicate whether the page is in browse mode or search mode. In browse mode, the user can navigate through the customers collection using the Next, Previous, First, Last, More, and Reset Buttons. The user can also request to go into search mode. In search mode, the page is cleared. The user can then enter the data to use to find matching customers and select a Find button to actually find the data. At this point, the app returns to browse mode to allow the user to examine the data. In the following exercise, you'll implement browse and search mode and add buttons that enable the user to search for data.

# To implement browse and search modes in the ViewModel

+   1. In the Customers project, open the ViewModel1 class in the Code and Text Editor window.

+   2. Add the following Command objects shown in bold to the list at the top of the ViewModel1 class. These commands will enable the user to enter browse mode, run a query, and return to browse mode, or just cancel search mode:

```
public int CurrentCustomerIndex { get => currentCustomer + 1; }
public Command SearchCustomers { get; private set; }
public Command RunQuery { get; private set; }
public Command CancelSearch { get; private set; }
public Command NextCustomer { get; private set; }
```

+   3. After the Move method, add the enumeration and field shown next. The enumeration specifies the modes that the ViewModel supports, and the EditMode field will indicate the current mode:

```
private enum EditMode { Browsing, Searching };
private EditMode editMode;
```

+   4. After the EditMode field, add the following IsBrowsing and IsSearching properties. These properties get and set the mode of the ViewModel:

```
public bool IsBrowsing
{
    get => this.editMode == EditMode.Browsing;
    private set
    {
        if (value)
        {
            this.editMode = EditMode.Browsing;
        }
        this.OnPropertyChanged(nameof(IsBrowsing));
        this.OnPropertyChanged(nameof(IsSearching));
    }
}
```