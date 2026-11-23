Next, you add the bubbling routed event to DataGrid control and name is BubblingRoutedEvent_Click as follows.

# Bubbling event - XAML Code

```
<DataGrid
    Name="gridViewData"
    Button.Click="BubblingRoutedEvent_Click"
    AutoGenerateColumns="False"
    ..
```

The following C# code snippet is an example of a case where this applies.

# BubblingRoutedEvent_Click event – C# Code

```
void BubblingRoutedEvent_Click (object sender, RoutedEventArgs e)
{
    try
    {
        //Get clicked button control from OriginalSource of e argument
        Button button = e.OriginalSource as Button;
        //Get DataGrid control based on Source of e argument
        DataGrid item = e.Source as DataGrid;
        //Get selected item from DataGrid control and cast to Employee
        Employee employee = item.SelectedItem as Employee;
        // If button is clicked, you can identify Delete or Notify button
        if (button != null )
        {
            // identify Delete or Notify button via Content property
            switch (button.Content.ToString())
            {
                case "Delete":
```