# LISTING 4-7 (continued)

```
{
    case 0: return 110;
    case 1: return 80;
    default: return 100; // 3rd wheel
}
public override void Selected (UIPickerView picker, int row, int component)
{
    app.DisplayText.Text = "You selected "
    + data[0] [picker.SelectedRowInComponent(0)] + " "
    + data[1] [picker.SelectedRowInComponent(1)] + " "
    + data[2] [picker.SelectedRowInComponent(2)];
}
```

If your components are dependent on each other, you might call the following two methods in your Selected method implementation:

+   - ReloadComponent: If the choice in one component affects what is displayed in the other/s, call this method for each one.
+   - Select: Forces selection of a specific row in a component. If you use ReloadComponent, you might also want to reset the selected row for that component to the first item, or you might keep track of previous selections and use that information.

Listing 4-8 shows how you would implement a two-level hierarchy in a UIPickerView, where different options in the second component depend on the choice in the first as shown in Figure 4-12.

# LISTING 4-8: PickerView03/Main.cs

![](bbox=[0.05, 0.585, 0.095, 0.635])

```
class ListBoxModel : UIPickerViewModel
{
    AppDelegate app;
    List<string> dal1;
    List<List<string>> data2;
    public ListBoxModel (AppDelegate appDelegate)
    {
        app = appDelegate;
        // separate data for each component
        dal1 = new List<string> {"Coffee", "Tea"};
        data2 = new List<List<string>> ();
        data2.Add (new List<string> {"Espresso", "Latte", "Cappuccino", "Macchiato"});
        data2.Add (new List<string> {"Black", "Green", "Peppermint", "Chai"});
    }
    public override int GetComponentCount (UIPickerView picker)
    {
        return 2;
    }
    public override int GetRowsInComponent (UIPickerView picker, int component)
    {
        if (component == 0)
        return dal1.Count;
    }
```