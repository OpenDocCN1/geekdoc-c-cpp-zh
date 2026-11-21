```
//Get a reference to the command window
CommandWindow cmdWindow =
    _applicationObject.Windows.Item(
        Constants.vsWindowKindCommandWindow).Object;

//Display some text in the command window
cmdWindow.OutputString("Hello, World!");

//Clear the command window
cmdWindow.Clear();
```