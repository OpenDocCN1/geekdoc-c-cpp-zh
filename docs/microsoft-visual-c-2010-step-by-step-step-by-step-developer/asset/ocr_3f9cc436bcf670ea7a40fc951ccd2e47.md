The text of the exception is “The calling thread cannot access this object because a different thread owns it”, and the line highlighted is the code that reads the data from the firstName text box.

+   8. On the Debug menu, click Stop Debugging and return to Visual Studio 2010.

You have attempted to use a thread to perform a long-running task in the background. This is a sound approach. The problem is that the security model implemented by WPF prevents any threads other than the thread that created a user interface object such as a control from accessing that object. This restriction prevents two or more threads from attempting to take control of the user input or modifying the data on the screen because this could result in corruption of your data.

You can work around this restriction in many ways, but the simplest solution is to gather the data to be saved into a structure in the method run by the user-interface thread and then pass this structure to the method run by the background thread. This is what you will do in the next exercise.

# Copy data from the user-interface thread to the background thread

+   1. In Visual Studio, on the Project menu, click Add New Item.

+   2. In the Add New Item – Bell Ringers dialog box, in the left pane expand Visual C# and then click Code. In the middle pane, click Code File. In the Name text box, type Member.cs and then click Add.

Visual Studio adds a blank code file called Member.cs to your project and displays it in the Code and Text Editor window.

+   3. Add the following using statements to the top of the Member.cs file:

```
using System;
using System.Collections.Generic;
```

+   4. In the Member.cs file, define the Member structure as shown next. This structure contains public properties that correspond to each of the fields on the form. The list of methods (tunes) that the member can ring is held as a List<string> collection (not a property).

```
struct Member
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string TowerName { get; set; }
    public bool IsCaptain { get; set; }
    public DateTime Membership { get; set; }
    public List<string> Methods;
}
```

+   5. Return to the MainWindow.xaml.cs file in the Code and Text Editor window.