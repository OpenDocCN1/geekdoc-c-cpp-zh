# LISTING 5-7 (continued)

```
```xml
</DockPanel>
</Border>
</Grid>
</UserControl>
```
```

Code file [VSContextControl.xaml] available for download at Wrox.com

This code does not contain anything special. Instead of using the default ListBox appearance, this source defines a simple ItemTemplate for the list box shown in Figure 5-32. Add the ContextItem.cs file to the ContextStartPageControl project to encapsulate information about context properties. This contains a very simple data object, as shown in Listing 5-8.

# LISTING 5-8: ContextItem.cs

```
```csharp
namespace ContextStartPageControl
{
    public class ContextItem
    {
        public ContextItem(string name, string value)
        {
            Name = name;
            Value = value;
        }
        public string Name { get; private set; }
        public string Value { get; private set; }
    }
}
```
```

Code file [ContextItem.cs] available for download at Wrox.com

The lion's share of the work is done in the code-behind file of the VSContextControl. It responds to the events when the control's DataContext property is set, or any of the properties behind the current data context change. When any of these changes occurs, the content of the ListBox is refreshed, as shown in Listing 5-9.

# LISTING 5-9: VSContextControl.xaml.cs

```
```csharp
using System.Windows;
using System.Windows.Controls;
using Microsoft.Internal.VisualStudio.PlatformUI;
using System.Linq;
namespace ContextStartPageControl
```
```