When you run the app in the simulator or on your physical device, the button displays, and you can click it to see a toast as shown in Figure 37-5.

![](bbox=[0.153, 0.133, 0.532, 0.672])

# ## Displaying Lists

A common scenario is to navigate to pages, and to display lists. This is shown with the next enhancement of the app. For doing this, let's first create a model.

# ### Defining a Model

The model is a simple class defining a few properties and overriding the ToString method (code file HelloAndroid/Models/SomeData.cs):

```
```csharp
public class SomeData
{
    public int Number { get; set; }
    public string Text { get; set; }
    public override string ToString() => $"{Number} {Text}";
}
```
```