```
"BA", "Science",
"Lincoln University",
"United States",
"2001", "Excellent"));
//Add the third Education object into ListView item
listView.Items.Add (new Education (
"M.B.A", "Business",
"Chicago University",
"United States",
"2003", "Excellent"));
//Add the fourth Education object into ListView item
listView.Items.Add (new Education (
"PhD", "Science",
"Columbus University",
"United States",
"2007", "Excellent"));
}
```

Finally, suppose that you have called DataBindingToListView method in Window_Loaded handler as follows.

# Window_Loaded handler – C# Code

```
private void Window_Loaded (object sender, RoutedEventArgs e)
{
//Add 5 items into comboBoxMaritalStatus control
comboBoxMaritalStatus.Items.Add ("Single");
comboBoxMaritalStatus.Items.Add ("Married");
comboBoxMaritalStatus.Items.Add ("Single Mom");
comboBoxMaritalStatus.Items.Add ("Divorce");
comboBoxMaritalStatus.Items.Add ("Others");
comboBoxMaritalStatus.SelectedIndex = 0;
//Add 4 items into comboBoxState control
```