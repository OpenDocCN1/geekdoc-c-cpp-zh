![](bbox=[0.253, 0.097, 0.781, 0.404])

To enable multi grouping you have to define a CollectionView that contains more than one GroupDescription that defines the criteria how to group. Here is example illustrates how to use CollectionView and GroupDescription to set the mutli grouping as follows.

# Multi Grouping – C# Code

```
//Call GetDefaultView method to get list of employee objects
CollectionView view = (CollectionView)
CollectionViewSource.GetDefaultView (
employees.ToList());
//The first group of employee based on State code
PropertyGroupDescription group = new PropertyGroupDescription
("StateCode");
//The second group of employee based on IsActivated code
view.GroupDescriptions.Add (group);
group = new PropertyGroupDescription ("IsActivated");
view.GroupDescriptions.Add (group);
gridViewData.ItemsSource = view;
```