
When you open this module, you can use the two combo boxes at the top of the code editor to generate event code-handling skeletons. From the left combo box, you can select the event category; from the right combo box, you can select the specific event in that category. For example, if you want to respond to an event when a solution is opened, select the SolutionEvents category from the left combo box, and the opened event in the right one, as shown in Figure 6-15.

![](img/82380937858cf194794c233587bd3c1e_266_0.png)

FIGURE 6-15: Adding a macro responding to a system event

You can put your macro code into the body of the generated event handler method. After building the macro, you can check that opening a solution triggers the event, popping up the message in the method body.

## Macro Samples

As discussed previously, recording macros and examining the Samples project can shorten your macro development learning curve. Let's take a look at a few code extracts and some explanations about their behavior. These samples intensively use the DTE automation model. Patterns used here also can support you when developing other kinds of extensibility components, such as add-ins and VSPackages.

### Accessing IDE Options

Macros often use Visual Studio IDE options for specific tasks. The IncreaseTextEditorFontSize and DecreaseTextEditorFontSize macros in the Accessibility module are good examples to demonstrate option usage.

```
Public Sub IncreaseTextEditorFontSize()
    Dim textEditorFontsAndColors As Properties
    textEditorFontsAndColors = DTE.Properties("FontsAndColors", "TextEditor")
    textEditorFontsAndColors.Item("FontSize").Value += fontSizeIncrement
End Sub

Public Sub DecreaseTextEditorFontSize()
    Dim textEditorFontsAndColors As Properties
    Dim fontSize As [Property]

    textEditorFontsAndColors = DTE.Properties("FontsAndColors", "TextEditor")
    fontSize = textEditorFontsAndColors.Item("FontSize")
    If fontSize.Value >= minimumSupportedEditorSize Then
        fontSize.Value = fontSizeIncrement
    End If
End Sub
```

The key to accessing IDE options is the Properties collection of the DTE object. This collection can be addressed with two indexes — the first being the name of the category, and the second being the name of the property page within that category. From the previous snippet, you can see that the FontsAndColors category defines the TextEditor property page.

First, you obtain an object representing that property page. The page holds a collection of objects, so go down to the one with the index of FontSize. Obviously, this is the size of the font used by the text editor.

> Note that this produced an object and not a value. You can use the Value property of fontSize to read and change the real value behind that object.

### Writing Output Messages

Macros can be very useful in outputting some project-related information that you cannot directly gain from the Visual Studio IDE. This information can be written to a pane in the output window.

The following sample can be found in the VSDebugger module and demonstrates how to write messages to an output pane:

```
Sub LastBreakReason()
    Dim outputWinPane As EnvDTE.OutputWindowPane

    outputWinPane = Utilities.GetOutputWindowPane("Debugger")
    Select Case DTE.Debugger.LastBreakReason
        Case dbgEventReason.dbgBreakReasonBreakpoint
            outputWinPane.OutputString("Breakpoint hit" + vbCrLf)
        Case dbgEventReason.dbgEventReasonNone
            outputWinPane.OutputString("No reason" + vbCrLf)
        Case dbgEventReason.dbgEventReasonExceptionNotHandled
            outputWinPane.OutputString("Exception not handled by the debugger" _
                + vbCrLf)
        Case dbgEventReason.dbgEventReasonExceptionThrown
            outputWinPane.OutputString("Exception thrown" + vbCrLf)
    End Select
End Sub
```

The output window displays a set of panes. The current pane can be selected in the “Show output from” combo box. When you want to write to a pane, the first task is to obtain a reference to an EnvDTE.OutputWindowPane object, and then you can call the OutputString method to display your message.

The Utilities class contains a method named GetOutputWindowPane that obtains the window pane object for you. As you can see from this method, you are not tied to using only the built-in output panes. You can also create custom window panes by specifying a unique name:

```
Function GetOutputWindowPane(ByVal Name As String,
    Optional ByVal show As Boolean = True) As OutputWindowPane
    Dim window As Window
    Dim outputWindow As OutputWindow
    Dim outputWindowPane As OutputWindowPane

    window = DTE.Windows.Item(EnvDTE.Constants.vsWindowKindOutput)
    If show Then window.Visible = True
    outputWindow = window.Object
    Try
        outputWindowPane = outputWindow.OutputWindowPanes.Item(Name)
    Catch ex As System.Exception
        outputWindowPane = outputWindow.OutputWindowPanes.Add(Name)
    End Try
    outputWindowPane.Activate()
    Return outputWindowPane
End Function
```

The OutputWindow object is the one responsible for the output panes. The method’s logic is straightforward. If it does not find the specified pane in the collection of existing window panes, it creates a new one and activates (displays) it.

### Traversing the Solution Hierarchy

With macros, you can traverse through the whole solution hierarchy, including the projects and their items in order to process them. The Utilities module implements a macro named ListProj that traverses through all items of the active project:

```
Sub ListProj()
    Dim project As Project
    Dim projectObjects As Object()
    Dim window As Window
    Dim target As Object

    window = DTE.Windows.Item(EnvDTE.Constants.vsWindowKindCommandWindow)
    projectObjects = DTE.ActiveSolutionProjects
    If projectObjects.Length = 0 Then
        Exit Sub
    End If
    project = DTE.ActiveSolutionProjects(0)
    If DTE.ActiveWindow Is window Then
        target = window.Object
    Else
        target = GetOutputWindowPane("List Project")
        target.Clear()
    End If
    ListProjAux(project.ProjectItems(), 0, target)
End Sub
```

ListProj accesses the active project through the ActiveSolutionProjects collection of the DTE object, and invokes ListProjAux to display items in that project.

There is another interesting feature that ListProj also implements. It checks if the macro is started from the Command window, and, in this case, it puts the output to that window; otherwise, it creates a “List Project” pane in the output window.

```
Sub ListProjAux(ByVal projectItems As EnvDTE.ProjectItems, _
    ByVal level As Integer, ByVal outputWinPane As Object)
    Dim projectItem As EnvDTE.ProjectItem

    For Each projectItem In projectItems
        If projectItem.Collection Is projectItems Then
            Dim projectItems2 As EnvDTE.ProjectItems
            Dim notSubCollection As Boolean

            OutputItem(projectItem, level, outputWinPane)
            projectItems2 = projectItem.ProjectItems
            notSubCollection = projectItems2 Is Nothing
            If Not notSubCollection Then
                ListProjAux(projectItems2, level + 1, outputWinPane)
            End If
        End If

    Next
End Sub
```

ListProjAux is used recursively to display project items. Each item keeps a collection of nested project items that is used as a base of a recursive approach. The OutputItem method is called for every traversed item in order to display filename information.

```
Sub OutputItem(ByVal projectItem As EnvDTE.ProjectItem, ByVal level As Integer, _
    ByVal outputWinPane As Object)
    Dim i As Integer = 0

    While (i < level)
        outputWinPane.OutputString(" ")
        i = i + 1
    End While
    outputWinPane.OutputString(projectItem.FileNames(1))
    outputWinPane.OutputString(Microsoft.VisualBasic.Constants.vbCrLf)
End Sub
```

OutputItem first writes out indenting whitespace according to the nesting level, and then displays the item's full filename.

Note that you can substitute OutputItem with your own custom method to process project items.

## Dealing with User Input

The Interaction object type in the Microsoft.VisualBasic namespace contains a method named InputBox that can be easily used to collect user input, as the following sample macro shows:

```
Sub SaveView()
    Dim name As String

    name = InputBox("Enter the name you want to save as:", "Save window layout")
    If (name = "") Then
        MsgBox("Empty string, enter a valid name.")
    Else
        DTE.WindowConfigurations.Add(name)
    End If
End Sub
```

As its name suggests, InputBox pops up a modal dialog where you can enter an input string. You can specify a label for the input and a caption for the dialog. The SaveView macro uses this information to create a new window configuration item with the specified name and saves it to the configuration settings.

By using the System.Windows.Forms namespace, you can create forms dynamically at run-time, and then show them. It may worth it to create simple modal dialogs, but if you need a more complex UI, you'd be better off working with Visual Studio add-ins.

## CREATING VISUAL STUDIO ADD-INS

As described earlier, Visual Studio has an extensibility point to integrate add-ins into the IDE. Add-ins are great tools to gain enhanced functionality. This section examines what add-ins are, and how you can use them. You will also build a small add-in to help you understand internal details through source code.

### Add-In Architecture

Add-ins are COM components that implement the following two COM interfaces:

- The IDTExtensibility2 interface is responsible for handling the life cycle of the add-in so that it can initialize and clean up after itself appropriately in the context of the IDE and the other add-ins.
- The IDTCommandTarget interface provides a way in which the add-in can handle commands the IDE routes to it.

COM components must be registered on the machine so that the IDE can work with them. Fortunately, the manual mechanism needed before Visual Studio 2008 has been changed to enable you to more easily deploy your custom add-ins, without any explicit registration.
