
The second RibbonTab is just used to demonstrate different controls that can be used within a ribbon control, for example, text box, check box, combo box, split button, and gallery elements. Figure 36-3 shows this tab open.

```
<RibbonTab Header="Ribbon Controls">
    <RibbonGroup Header="Sample">
        <RibbonCheckBox Label="CheckBox" />
        <RibbonCheckBox Label="CheckBox" />
        <RibbonComboBox Label="Combo1" />
        <Label>One</Label>
        <Label>Two</Label>
        <Label>Three</Label>
    </RibbonGroup>
    <RibbonTextBox />
    <RibbonSplitButton Label="Split Button">
    <RibbonMenuItem Header="One" />
    <RibbonMenuItem Header="Two" />
    </RibbonSplitButton>
    <RibbonComboBox Label="Combo1" IsEditable="False">
    <RibbonGallery SelectedValuePaths="Content" MaxColumnCount="1"
        SelectedValue="Green">
        <RibbonGalleryCategory>
            <RibbonGalleryItem Content="Red" Foreground="Red" />
            <RibbonGalleryItem Content="Green" Foreground="Green" />
            <RibbonGalleryItem Content="Blue" Foreground="Blue" />
        </RibbonGalleryCategory>
    </RibbonGallery>
    <RibbonGallery>
    </RibbonGroup>
</RibbonTab>
```

![](img/9fdff676649c44eb6299d9627f96c2c3_1166_0.png)

FIGURE 36-3

> NOTE For additional information about the Ribbon control, read Chapter 30, “Managed Extensibility Framework,” in which ribbon items are built dynamically.

## COMMANDING

Commanding is a WPF concept that creates a loose coupling between the source of an action (for example, a button) and the target that does the work (for example, a handler method). This concept is based on the Command pattern from the Gang of Four. Events are strongly coupled (at least with XAML 2006). Compiling the XAML code that includes references to events requires that the code-behind has a handler implemented and available at compile time. With commands, the coupling is loose.

The action that is executed is defined by a command object. Commands implement the interface ICommand. Command classes that are used by WPF are RoutedCommand and a class that derives from it, RoutedUICommand. RoutedUICommand defined using an additional Text property that is not defined by ICommand. This property can be used as textual information in the UI. ICommand defines the methods Execute and CanExecute, which are executed on a target object.

The command source is an object that invokes the command. Command sources implement the interface ICommandSource. Examples of such command sources are button classes that derive from ButtonBase, Hyperlink, and InputBinding. KeyBinding and MouseBinding are examples of InputBinding derived classes. Command sources have a Command property whereby a command object implementing ICommand can be assigned. This fires the command when the control is used, such as with the click of a button.

The command target is an object that implements a handler to perform the action. With command binding, a mapping is defined to map the handler to a command. Command bindings define what handler is invoked on a command. Command bindings are defined by the CommandBinding property that is implemented in the UIElement class. Thus, every class that derives from UIElement has the CommandBinding property. This makes finding the mapped handler a hierarchical process. For example, a button that is defined within a StackPanel that is inside a ListBox—which itself is inside a grid—can fire a command. The handler is specified with command bindings somewhere up the tree—such as with command bindings of a window. The next section changes the implementation of the BooksDemo project to use commands.

### Defining Commands

.NET gives you classes that return predefined commands. The ApplicationCommands class defines the static properties New, Open, Close, Print, Cut, Copy, Paste, and others. These properties return RoutedUICommand objects that can be used for a specific purpose. Other classes offering commands are NavigationCommands and MediaCommands. NavigationCommands is self-explanatory, providing commands that are common for navigation such as GoToPage, NextPage, and PreviousPage. MediaCommands are useful for running a media player, with Play, Pause, Stop, Rewind, and Record.

It's not hard to define custom commands that fulfill application domain-specific actions. For this, the BooksCommands class is created, which returns RoutedUICommands with the ShowBook and ShowBooksList properties. You can also assign an input gesture to a command, such as KeyGesture or MouseGesture. In the following example, a KeyGesture is assigned that defines the key B with the Alt modifier. An input gesture is command source, so clicking the Alt+B combination invokes the command (code file BooksDemo/BooksCommands.cs):

```
public static class BooksCommands
{
    private static RoutedUICommand showBook;
    public static ICommand ShowBook
    {
        get
        {
            return showBook ?? (showBook = new RoutedUICommand("Show Book",
                "ShowBook", typeof(BooksCommands)));
        }
    }
    private static RoutedUICommand showBooksList;
    public static ICommand ShowBooksList
    {
        get
        {
            if (showBooksList == null)
            {
                showBooksList = new RoutedUICommand("Show Books", "ShowBooks",
                    typeof(BooksCommands));
                showBooksList.InputGestures.Add(new KeyGesture(Key.B, ModifierKeys.Alt));
            }
            return showBooksList;
        }
    }
}
```

### Defining Command Sources

Every class that implements the ICommandSource interface can be a source of commands, such as Button and MenuItem. Inside the Ribbon control created earlier, the Command property is assigned to several RibbonButton elements, e.g., in the quick access toolbar, as shown in the following code snippet (XAML file BooksDemo/MainWindow.xaml):

```
<Ribbon.QuickAccessToolBar>
    <RibbonQuickAccessToolBar>
        <RibbonButton SmallImageSource="Images/one.png"
Command="local:BooksCommands.ShowBook" />
<RibbonButton LargeImageSource="Images/list.png"
SmallImageSource="Images/listSmall.png" />
</RibbonQuickAccessToolBar>
</Ribbon.QuickAccessToolBar>
```

Predefined commands such as ApplicationCommands.Cut, Copy, and Paste are assigned to the Command property of RibbonButton elements as well. With the predefined commands the shorthand notation is used:

```
<RibbonGroup Header="Clipboard">
<RibbonButton Command="Cut" Label="Paste" />
<RibbonButton LargeImageSource="Images/paste.png" />
<RibbonButton Command="Cut" SmallImageSource="Images/cut.png" />
<RibbonButton Command="Copy" SmallImageSource="Images/copy.png" />
<RibbonButton Command="Undo" LargeImageSource="Images/undo.png" />
</RibbonGroup>
```

### Command Bindings

Command bindings need to be added to connect them to handler methods. In the following example, the command bindings are defined within the Window element so these bindings are available to all elements within the window. When the command ApplicationCommands.Close is executed, the OnClose method is invoked. When the command BooksCommands.ShowBooksList is executed, the OnShowBooksList method is called:

```
<Window.CommandBindings>
<CommandBinding Command="Close" Executed="OnClose" />
<CommandBinding Command="local:BooksCommands.ShowBooksList"
Executed="OnShowBooksList" />
</Window.CommandBindings>
```

With command binding you can also specify the CanExecute property, whereby a method is invoked to verify whether the command is available. For example, if a file is not changed, the ApplicationCommands.Save command could be unavailable.

The handler needs to be defined with an object parameter, for the sender, and ExecutedRoutedEventArgs, where information about the command can be accessed (code file BooksDemo/MainWindow.xaml.cs):

```
private void OnClose(object sender, ExecutedRoutedEventArgs e)
{
Application.Current.Shutdown();
}
```

> NOTE You can also pass parameters with a command. You can do this by specifying the CommandParameter property with a command source, such as the MenuItem. To access the parameters use the Parameter property of ExecutedRoutedEventArgs.

Command bindings can also be defined by controls. The TextBox control defines bindings for ApplicationCommands.Cut, ApplicationCommands.Copy, ApplicationCommands.Paste, and ApplicationCommands.Undo. This way, you only need to specify the command source and use the existing functionality within the TextBox control.

## DATA BINDING

WPF data binding takes another huge step forward compared with previous technologies. Data binding gets data from .NET objects for the UI or the other way around. Simple objects can be bound to UI elements, lists of objects, and XAML elements themselves. With WPF data binding, the target can be any dependency
