```
using System;
using Extensibility;
using EnvDTE;
using EnvDTE80;
using Microsoft.VisualBasic;
using System.Windows.Forms;

public class Connect : IDTExtensibility2
{
    private DTE2 _applicationObject;
    private AddIn _addInInstance;

    public void ExecCommandWindow()
    {
        CommandWindow cmdWindow = (CommandWindow)
        _applicationObject.Windows.Item(
        EnvDTE.Constants.vsWindowKindCommandWindow).Object;

        //Display some text in the command window
        cmdWindow.OutputString("Executing command from the automation OM...");

        //Send some command strings to the command window and execute
        //them...
    }
}
```