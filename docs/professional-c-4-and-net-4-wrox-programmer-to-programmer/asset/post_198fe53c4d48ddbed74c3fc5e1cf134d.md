
<Label Style="{StaticResource labelStyle}"
	Content="{Binding XPath=Title}">
	<Grid.Row>
		<x:Static Member="Grid.Row="1" />
	</Grid.Row>
	<Label Style="{StaticResource labelStyle}"
		Content="{Binding XPath=#text}"
		Grid.Row="2" Grid.Column="1" />
</Grid>
</Window>

Figure 36-10 shows the result of the XML binding.

![](img/70ec1e507fa16a933b9a183760a019c9_1118_0.png)

Figure 36-10

> If XML data should be shown hierarchically, you can use the TreeView control.

## Binding Validation

Several options are available to validate data from the user before it is used with the .NET objects. These options are:

- Handling exceptions
- Data error information
- Custom validation rules

### Handling Exceptions

One of the options demonstrated here is that the .NET class throws an exception if an invalid value is set as shown in the class SomeData. The property Value1 accepts only values larger or equal to 5 and smaller than 12:

```
public class SomeData
{
	private int value1;
	public int Value1
	{
		get
		{
			return value1;
		}
		set
		{
			if (value < 5 || value > 12)
				throw new ArgumentException(
					"value must not be less than 5 or greater than 12");
			value1 = value;
		}
	}
}
```

In the constructor of the MainWindow class, a new object of the class SomeData is initialized and passed to the DataContext for data binding:

```
public partial class MainWindow : Window
{
    private SomeData p1 = new SomeData { Value1 = 11 };

    public MainWindow()
    {
        InitializeComponent();
        this.DataContext = p1;
    }
}
```

code snippet ValidationDemo/MainWindow.xaml.cs

The event handler method OnShowValue displays a message box to show the actual value of the SomeData instance:

```
private void OnShowValue(object sender, RoutedEventArgs e)
{
    MessageBox.Show(p1.Value1.ToString());
}
```

With simple data binding, here the Text property of a TextBox is bound to the Value1 property. If you run the application now and try to change the value to one that is not valid, you can verify that the value never changed by clicking the Submit button. WPF catches and ignores the exception thrown by the set accessor of the property Value1:

```
<Label Margin="5" Grid.Row="0" Grid.Column="0" >Value1:</Label>
<TextBox Margin="5" Grid.Row="0" Grid.Column="1"
    Text="{Binding Path=Value1}" />
```

code snippet ValidationDemo/MainWindow.xaml

To display an error as soon as the context of the input field changes, you can set the ValidatesOnExceptions property of the Binding markup extension to True. With an invalid value (as seen as the exception is thrown when the value should be set), the TextBox is surrounded by a red line, as shown in Figure 36-11.

```
<Label Margin="5" Grid.Row="0" Grid.Column="0" >Value1:</Label>
<TextBox Margin="5" Grid.Row="0" Grid.Column="1"
    Text="{Binding Path=Value1, ValidatesOnExceptions=True}" />
```

![](img/70ec1e507fa16a933b9a183760a019c9_1119_0.png)

Figure 36-11

To return the error information in a different way to the user, you can assign the attached property ErrorTemplate that is defined by the Validation class to a template defining the UI for errors. The new template to mark the error is shown here with the key validationTemplate. The ControlTemplate puts a red exclamation point in front of the existing control content:

```
<ControlTemplate x:Key="validationTemplate">
    <DockPanel>
        <TextBlock Foreground="Red" FontSize="20">*</TextBlock>
        <AdornedElementPlaceholder/>
    </DockPanel>
</ControlTemplate>
```

Setting the validationTemplate with the Validation.ErrorTemplate attached property activates the template with the TextBox:

```
<Label Margin="5" Grid.Row="0" Grid.Column="0" >Value1:</Label>
<TextBox Margin="5" Grid.Row="0" Grid.Column="1"
    Text="{Binding Path=Value1, ValidatesOnExceptions=True}"
    Validation.ErrorTemplate="{StaticResource validationTemplate}" />
```

![](img/70ec1e507fa16a933b9a183760a019c9_1119_1.png)

Figure 36-12

The new look of the application is shown in Figure 36-12.

> Another option for a custom error message is to register to the Error event of the Validation class. Here the property NotifyOnValidationError must be set to true.

The error information itself can be accessed from the Errors collection of the Validation class. To display the error information in the ToolTip of the TextBox you can create a property trigger as shown. The trigger is activated as soon as the HasError property of the Validation class is set to True. The trigger sets the ToolTip property of the TextBox

```
<Style TargetType="{x:Type TextBox}">
<Style.Triggers>
<Trigger Property="Validation.HasError" Value="True">
<Setter Property="ToolTip"
Value="{Binding RelativeSource={RelativeSource Self},
Path=(Validation.Errors)[0].ErrorContent}" />
</Trigger>
</Style.Triggers>
</Style>
```

### Data Error Information

Another way to deal with errors is if the .NET object implements the interface IDataErrorInfo.

The class SomeData is now changed to implement the interface IDataErrorInfo. This interface defines the property Error and an indexer with a string argument. With WPF validation during data binding, the indexer is called and the name of the property to validate is passed as the columnName argument. With the implementation the value is verified if it is valid, and an error string is passed otherwise. Here the validation is done on the property Value2 that is implemented by using the C# 3.0 simple property notation:

```
public class SomeData: IDataErrorInfo
{
//...
public int Value2 { get; set; }
string IDataErrorInfo.Error
{
get
{
return null;
}
}
string IDataErrorInfo.this[string columnName]
{
get
{
if (columnName == "Value2")
{
if (this.Value2 < 0 || this.Value2 > 80)
return "age must not be less than 0 or greater than 80";
}
return null;
}
}
}
```

> With a .NET entity class, it would not be clear what an indexer would return; for example, what would you expect from an object of type Person calling an indexer? That’s why it is best to do an explicit implementation of the interface IDataErrorInfo. This way this indexer can be accessed only by using the interface, and the .NET class could do a different implementation for other purposes.

If you set the property ValidatesOnDataErrors of the Binding class to true, the interface IDataErrorInfo is used during binding. Here, when the TextBox is changed, the binding mechanism invokes the indexer of the interface and passes Value2 to the columnName variable:

```
<Label Margin="5" Grid.Row="1" Grid.Column="0" >Value2:</Label>
<TextBox Margin="5" Grid.Row="1" Grid.Column="1"
Text="{Binding Path=Value2, ValidatesOnDataErrors=True}" />
```

code snippet ValidationDemo/MainWindow.xaml

### Custom Validation Rules

To get more control of the validation you can implement a custom validation rule. A class implementing a custom validation rule needs to derive from the base class ValidationRule. With the previous two examples, validation rules have been used as well. Two classes that derive from the abstract base class ValidationRule are DataErrorValidationRule and ExceptionValidationRule. DataErrorValidationRule is activated by setting the property ValidatesOnDataErrors and uses the interface IDataErrorInfo. ExceptionValidationRule deals with exceptions and is activated by setting the property ValidatesOnExceptions.

Here a validation rule is implemented to verify for a regular expression. The class RegularExpressionValidationRule derives from the base class ValidationRule and overrides the abstract method Validate() that is defined by the base class. With the implementation, the Regex class from the namespace System.Text.RegularExpressions is used to validate the expression defined by the Expression property:

```
public class RegularExpressionValidationRule : ValidationRule
{
    public string Expression { get; set; }
    public string ErrorMessage { get; set; }

    public override ValidationResult Validate(object value,
        CultureInfo cultureInfo)
    {
        ValidationResult result = null;
        if (value == null)
        {
            Regex regex = new Regex(Expression);
            bool isMatch = regex.IsMatch(value.ToString());
            result = new ValidationResult(isMatch, ErrorMessage);
        }
        return result;
    }
}
```

> Regular expressions are explained in Chapter 9.
