CalculateCommand property like so:

```
public IDelegateCommand CalculateCommand { protected set; get; }
```

The View Model also defines two methods named ExecuteCalculate and CanExecuteCalculate:

```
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

```
this.CalculateCommand = new DelegateCommand(ExecuteCalculate, CanExecuteCalculate);
```

Now that you see the general idea, let's look at the View Model for the keypad. The class derives from BindableBase for the INotifyPropertyChanged implementation. For the text entered into and displayed by the keypad, this View Model defines two properties named InputString and the formatted version, DisplayText.

The View Model also defines two properties of type IDelegateCommand named AddCharacterCommand (for all the numeric and symbol keys) and DeleteCharacterCommand. These properties are created by instantiating DelegateCommand with the methods ExecuteAddCharacter, ExecuteDeleteCharacter, and CanExecuteDeleteCharacter. There's no CanExecuteAddCharacter because the keys are always valid.

Project: KeypadWithViewModel | File: KeypadViewModel.cs

```
using System;
using KeypadWithViewModel.Common;
```

```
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
```