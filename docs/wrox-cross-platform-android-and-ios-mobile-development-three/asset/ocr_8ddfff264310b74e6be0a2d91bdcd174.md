![](bbox=[0.056, 0.086, 0.646, 0.273])

# # Multiple Component Picker

UIPickers can also show multiple components, which can be independent or related.

A multiple component picker uses the same methods as before, except the return values must change depending on which component is passed in. There is an additional method, GetComponentWidth, to set the width of each component.

Listing 4-7 shows the code required to enable the three-wheeled example from Figure 4-11.

```
```csharp
class ListBoxModel : UIPickerViewModel
{
    AppDelegate app;
    List<List<string>> data;
    public ListBoxModel(AppDelegate appDelegate)
    {
        app = appDelegate;
        data = new List<List<string>>();
        data.Add(new List<string> {"Coffee","Tea","Chocolate"});
        data.Add(new List<string> {"Black","Milk","Skim","Soy"});
        data.Add(new List<string> {"straight","1 sugar","2 sugars","3 sugars"});
    }
    public override int GetComponentCount (UIPickerView picker)
    {
        return data.Count;
    }
    public override int GetRowsInComponent (UIPickerView picker, int component)
    {
        return data[component].Count;
    }
    public override string GetTitle (UIPickerView picker, int row, int component)
    {
        return data[component][row];
    }
    public override float GetComponentWidth (UIPickerView picker, int component)
    {
        switch (component)
```
```