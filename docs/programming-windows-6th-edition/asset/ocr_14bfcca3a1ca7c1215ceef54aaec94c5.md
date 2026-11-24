```
public BlankPage()
{
    this.InitializeComponent();

    IEnumerable<PropertyInfo> properties = typeof(Colors).GetTypeInfo().DeclaredProperties;

    foreach (PropertyInfo property in properties)
    {
        Color clr = (Color)property.GetValue(null);
        ColorItem clrItem = new ColorItem(property.Name, clr);
        stackPanel.Children.Add(clrItem);
    }
}
```

Each ColorItem is instantiated with a name and Color and then added to the StackPanel.

# Creating Windows Runtime Libraries

Let's create another version of this program, but this time the ColorItem class will be in a library that can be shared with other projects.

You can create a Visual Studio solution containing only a library project, but this is rarely done for a new library. As you're developing the code in the library, you want to test it, and it really helps to have an application project in the same solution for that purpose. It's much more common to develop libraries in conjunction with an application and then share those libraries later if desired.

So let's create a new application project named ColorList3. In the Solution Explorer, add a library project to the solution by right-clicking the solution name and selecting Add New Project. (Or pick Add New Project from the File menu.) In the Add New Project dialog box, select Visual C# and Windows Metro Style at the left and Class Library among the available templates.

Generally, a library has a multilevel name separated by periods. This name also becomes the default namespace for that project. The library name usually begins with a company name (or its equivalent), so for this example I chose a library name of Petzold.Windows8.Controls.

In a new library, Visual Studio automatically creates a file named Class1.cs, but you can delete that. Now right-click the library project and select Add and New Item, and in the Add New Item dialog box, select User Control and give it a name of ColorItem. I decided to enhance the visuals of this ColorItem a little beyond the one you've already seen:

Solution: ColorList3 | Project: Petzold.Windows8.Controls | File: ColorItem.xaml (excerpt)

```
<UserControl ... >
    <Grid>
        <Border BorderBrush="{StaticResource ApplicationTextBrush}"
                BorderThickness="1"
                Width="336"
                Margin="6">
```