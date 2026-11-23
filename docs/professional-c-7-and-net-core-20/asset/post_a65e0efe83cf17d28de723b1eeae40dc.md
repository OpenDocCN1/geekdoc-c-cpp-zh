
## Replacing the Content of the Button

A button is a ContentControl and can have any content. The following sample adds a Grid control to the button that contains an Ellipse and a TextBlock. The button also defines a Click event, to demonstrate it looks different, but it acts the same (code file ControlsSample/Views/ButtonsPage.xaml):

```xml
<Button Margin="12" Click="OnButtonClick">
    <Grid>
        <Ellipse Width="200" Height="90" Fill="red" />
        <TextBlock HorizontalAlignment="Center" VerticalAlignment="Center"
            Text="Click Me!" FontSize="24" />
    </Grid>
</Button>
```

![](img/f39ef1cbdb002552be11a83e02969baf_1190_0.png)

FIGURE 33-19

In Figure 33-19 you can see the new look of the button. The Content property replaces the foreground, but the button still has the default background.

> **NOTE** To replace the complete look of the button, including the background, and to make the button non-rectangular, you need to create a ControlTemplate for the button. How this can be done is explained in Chapter 35.

## Linking with the HyperlinkButton

With the HyperlinkButton you can easily activate other apps. The NavigateUri property can be set to a URL, and clicking the button opens the default browser to open the web page.

```xml
<HyperlinkButton NavigateUri="https://csharp.christiannagel.com/"
    Content="C# Infos" Grid.Column="2"
    Style="{StaticResource TextBlockStyle}" FontSize="24" />
```

The HyperlinkButton by default looks like a link in the browser. With the HyperlinkButton, you can either set the NavigateUri or define a Click event, but you can’t do both. As an action to a Click event, you can, for example, programmatically navigate to another page. Navigation is explained in the section “Navigation.”

You can not only assign http:// or https:// values to the NavigateUri property but also use ms-appx:// to activate other apps.

## Items Controls

Contrary to a ContentControl, an ItemsControl can contain a list of items. With an ItemsControl you can either define items with the Items property or fill it using data binding and the ItemsSource property. You cannot use both.

| CONTROL | DESCRIPTION |
| :--- | :--- |
| ItemsControl | The ItemsControl is the base class for all other items controls and can also be used directly to display a list of items. |
| Pivot | The Pivot control is a control for creating a tab-like behavior for the application. Read the section “Navigation” for more information on this control. |
| AutoSuggestBox | The AutoSuggestBox replaces the previous SearchBox. With the AutoSuggestBox, the user can enter text, and the control offers auto-completion. Read Chapter 36, “Advanced Windows Apps,” for more information using this control. |
| ListBox<br>ComboBox<br>FlipView | ListBox, ComboBox, and FlipView are three items controls that derive from the base class Selector. Selector derives from ItemsControl and adds the SelectedItem and SelectedValue properties to make it possible to select an item from a collection. The ListBox shows a list the user can select from. The ComboBox combines a TextBox and a drop-down list to allow the selection of a list while using less screen space. The FlipView control allows using touch interaction to flip through a list of items while only one item is shown. |
| ListView<br>GridView | ListView and GridView derive from the base class ListViewBase, which derives from Selector—so these are the most powerful selectors. ListViewBase offers additional drag and drop of items, reordering of items, adds a header and a footer, and allows selecting multiple items. The ListView displays items vertically (but you can also create a template to have the list horizontally). The GridView displays items with rows and columns. |

## Flyouts

Flyouts are used to open a window above other UI elements—for example, a context menu. All flyouts derive from the base class FlyoutBase. The FlyoutBase class defines a Placement property that allows defining where the flyout should be positioned. It can be centered in the screen or positioned around the target element.

| CONTROL | DESCRIPTION |
| :--- | :--- |
| MenuFlyout | The MenuFlyout control is used to display a list of menu items. |
| Flyout | The Flyout control can contain one item that you can customize with XAML elements. |

## DATA BINDING

Data binding is an extremely important concept with XAML-based apps. Data binding gets data from .NET objects to the UI or the other way around. Simple objects can be bound to UI elements, a list of objects, and XAML elements themselves. With data binding, the target can be any dependency property of a XAML element, and every property of a CLR object can be the source. Because XAML elements also offer .NET properties, every XAML element can be the source as well. Figure 33-20 shows the connection between the source and the target. The binding defines the connection.

![](img/f39ef1cbdb002552be11a83e02969baf_1191_0.png)

Binding supports several binding modes between the target and source. With one-way binding, the source information goes to the target, but if the user changes information in the user interface, the source is not updated. For updates to the source, two-way binding is required.

The following table shows the binding modes and their requirements.

| BINDING MODE | DESCRIPTION |
| :--- | :--- |
| One-time | Binding goes from the source to the target and occurs only once when the application is started or the data context changes. Here, you get a snapshot of the data. |
| One-way | Binding goes from the source to the target. This is useful for read-only data, because it is not possible to change the data from the user interface. To get updates to the user interface, the source must implement the interface INotifyPropertyChanged. |
| Two-way | With two-way binding, the user can make changes to the data from the UI. Binding occurs in both directions—from the source to the target and from the target to the source. The source needs to implement read/write properties so that changes can be updated from the UI to the source. |
| One-way-to-source | With one-way-to-source binding, if the target property changes, the source object is updated. This binding is not available with UWP, but with WPF and Xamarin. |

> **NOTE** UWP supports two binding types. Traditional binding using the Binding markup extension, and the new compiled binding using the x:Bind markup extension. Be aware that the defaults with the binding modes differ between these binding types, so it’s best to always specify the binding mode. This section has the main focus on the new compiled binding. Later in the section “Traditional Binding,” the older binding type is compared.

Data binding involves many facets besides the binding modes. This section provides binding to simple .NET objects, and binding to lists. Using change notifications, the UI is updated with changes in the bound objects. This section also describes dynamically selecting data templates.

Let’s start with the DataBindingSamples sample application. The app shows a list of books and allows the user to select a book to see the book details.

## Change Notification with INotifyPropertyChanged

First, the model is created. To get updates to the user interface when property values change, the interface INotifyPropertyChanged needs to be implemented. For reusing this implementation, the BindableBase class is created that implements this interface. The interface defines the PropertyChanged event handler. This event is fired from the method OnPropertyChanged. The method Set is used to change a property value and to fire the PropertyChanged event. If the value to be set is not different to the current value, no event is fired, and the method just returns false. Only with different values, the property is set to the new value, and the PropertyChanged event is fired. This method makes use of the caller information feature from C# using the attribute CallerMemberName. Defining the parameter propertyName as an optional parameter with this attribute, the C# compiler passes the name of the property with this parameter, so it’s not necessary to add a hard-coded string to the code (code file DataBindingSamples/Models/BindableBase.cs):

```
public abstract class BindableBase : INotifyPropertyChanged
{
}
```
