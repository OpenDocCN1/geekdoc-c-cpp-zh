
This class implements Execute and CanExecute methods, but these methods merely call the methods saved as fields. These fields are set by the constructor of the class from constructor arguments.

For example, if the calculator View Model has a command to calculate, it can define the CalculateCommand property like so:

```csharp
public IDelegateCommand CalculateCommand { protected set; get; }
```

The View Model also defines two methods named ExecuteCalculate and CanExecuteCalculate:

```csharp
void ExecuteCalculate(object param)
{
    ...
}
bool CanExecuteCalculate(object param)
{
    ...
}
```

The constructor of the View Model class creates the CalculateCommand property by instantiating DelegateCommand with these two methods:

```csharp
this.CalculateCommand = new DelegateCommand(ExecuteCalculate, CanExecuteCalculate);
```

Now that you see the general idea, let's look at the View Model for the keypad. The class derives from BindableBase for the INotifyPropertyChanged implementation. For the text entered into and displayed by the keypad, this View Model defines two properties named InputString and the formatted version, DisplayText.

The View Model also defines two properties of type IDelegateCommand named AddCharacterCommand (for all the numeric and symbol keys) and DeleteCharacterCommand. These properties are created by instantiating DelegateCommand with the methods ExecuteAddCharacter, ExecuteDeleteCharacter, and CanExecuteDeleteCharacter. There's no CanExecuteAddCharacter because the keys are always valid.

Project: KeypadWithViewModel | File: KeypadViewModel.cs

```csharp
using System;
using KeypadWithViewModel.Common;

namespace KeypadWithViewModel
{
    public class KeypadViewModel : BindableBase
    {
        string inputString = "";
        string displayText = "";
        char[] specialChars = { '*', '#' };

        // Constructor
        public KeypadViewModel()
        {
            this.AddCharacterCommand = new DelegateCommand(ExecuteAddCharacter);
            this.DeleteCharacterCommand =
                new DelegateCommand(ExecuteDeleteCharacter, CanExecuteDeleteCharacter);
        }

        // Public properties
        public string InputString
        {
            protected set
            {
                bool previousCanExecuteDeleteChar = this.CanExecuteDeleteCharacter(null);
                if (this.SetProperty<string>(ref inputString, value))
                {
                    this.DisplayText = FormatText(inputString);
                    if (previousCanExecuteDeleteChar != this.CanExecuteDeleteCharacter(null))
                        this.DeleteCharacterCommand.RaiseCanExecuteChanged();
                }
            }
            get { return inputString; }
        }

        public string DisplayText
        {
            protected set { this.SetProperty<string>(ref displayText, value); }
            get { return displayText; }
        }

        // ICommand implementations
        public IDelegateCommand AddCharacterCommand { protected set; get; }
        public IDelegateCommand DeleteCharacterCommand { protected set; get; }

        // Execute and CanExecute methods
        void ExecuteAddCharacter(object param)
        {
            this.InputString += param as string;
        }
        void ExecuteDeleteCharacter(object param)
        {
            this.InputString = this.InputString.Substring(0, this.InputString.Length - 1);
        }
        bool CanExecuteDeleteCharacter(object param)
        {
            return this.InputString.Length > 0;
        }

        // Private method called from InputString
        string FormatText(string str)
        {
            bool hasNonNumbers = str.IndexOfAny(specialChars) != -1;
            string formatted = str;
            if (hasNonNumbers || str.Length < 4 || str.Length > 10)
            {
            }
            else if (str.Length < 8)
            {
                formatted = String.Format("{0}-{1}", str.Substring(0, 3),
                    str.Substring(3));
            }
            else
            {
                formatted = String.Format("{0} ({1}-{2}", str.Substring(0, 3),
                    str.Substring(3, 3),
                    str.Substring(6));
            }
            return formatted;
        }
    }
}
```

The ExecuteAddCharacter method expects that the parameter is the character entered by the user. This is how the single command is shared among multiple buttons.

The CanExecuteDeleteCharacter returns true only if there are characters to delete. The delete button should be disabled otherwise. But this method is called only initially when the binding is first established and thereafter only if the CanExecuteChanged event is fired. The logic to fire this event is in the set access of InputString, which compares the CanExecuteDeleteCharacter return values before and after the input string is modified.

The XAML file instantiates the View Model as a resource and then defines a DataContext in the Grid. Notice the simplicity of the Command bindings on the thirteen Button controls and the use of CommandParameter on the numeric and symbol keys:

Project: KeypadWithViewModel | File: BlankPage.xaml (excerpt)

```xml
<Page ... >
    <Page.Resources>
        <local:KeypadViewModel x:Key="viewModel" />
    </Page.Resources>
    <Grid Background="{StaticResource ApplicationPageBackgroundBrush}"
        DataContext="{StaticResource viewModel}">
        <Grid HorizontalAlignment="Center"
            VerticalAlignment="Center"
            Width="288">
            <Grid.Resources>
                <Style TargetType="Button">
                    <Setter Property="ClickMode" Value="Press" />
                    <Setter Property="HorizontalAlignment" Value="Stretch" />
                    <Setter Property="Height" Value="72" />
                    <Setter Property="FontSize" Value="36" />
                </Style>
            </Grid.Resources>
            <Grid.RowDefinitions>
                <RowDefinition Height="Auto" />
                <RowDefinition Height="Auto" />
                <RowDefinition Height="Auto" />
                <RowDefinition Height="Auto" />
            </Grid.RowDefinitions>

            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="*" />
                <ColumnDefinition Width="*" />
                <ColumnDefinition Width="*" />
            </Grid.ColumnDefinitions>

            <Grid Grid.Row="0" Grid.Column="0" Grid.ColumnSpan="3">
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="*" />
                    <ColumnDefinition Width="Auto" />
                </Grid.ColumnDefinitions>

                <Border Grid.Column="0"
                    HorizontalAlignment="Left">

                    <TextBlock Text="{Binding DisplayText}"
                        HorizontalAlignment="Right"
                        VerticalAlignment="Center"
                        FontSize="24" />
                </Border>

                <Button Content="&#x21E6;"
                    Command="{Binding DeleteCharacterCommand}"
                    Grid.Column="1"
                    FontFamily="Segoe Symbol"
                    HorizontalAlignment="Left"
                    Padding="0"
                    BorderThickness="0" />
            </Grid>

            <Button Content="1"
                Command="{Binding AddCharacterCommand}"
                CommandParameter="1"
                Grid.Row="1" Grid.Column="0" />

            ...

            <Button Content="#"
                Command="{Binding AddCharacterCommand}"
                CommandParameter="#"
                Grid.Row="4" Grid.Column="2" />
        </Grid>
    </Grid>
</Page>
```

The really boring part of this project is the code-behind file, which now contains nothing but a call to InitializeComponent.

Mission accomplished.
