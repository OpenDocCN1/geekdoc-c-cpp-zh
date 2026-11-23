before data binding. The code, which appears in Listing 7.7, works just fine, producing the result shown in Figure 7.6. When we tried to add the same user instruction to the top of the combo box in FormEmployee, using the same Union clause to do so, it failed. However, if we Unioned the user instruction to the end of this list, by swapping the two sides of the Union, the code succeeded.

# Listing 7.7: Unioning Two Lists

```
private List<string> topOfList =
    new List<string>
    {
        new string[1] { "Select your Employee No." }
    };

private List<int> EmployeeIDs =
    new List<int>
    {
        new int[] { 1, 2, 3, 4, 5, 6, 7, 8, 9 } }
    };

cbxEmployeeID.DisplayMember = "Text";
cbxEmployeeID.ValueMember = "Id";
cbxEmployeeID.DataSource =
    (
        topOfList
        .Select(instruction =>
        new
        {
            Id = 0,
            Text = instruction
        }))
    .Union(
        EmployeeIDs
        .Select(item =>
        new
        {
            Id = item,
            Text = item.ToString()
        }))
    ).ToList();
```

The moral of the story is that we should expect that one anonymous class would be different from another anonymous class and that any attempt to cast from one type to another, however implicit it may be, may fail regardless of how similar their definitions may appear.