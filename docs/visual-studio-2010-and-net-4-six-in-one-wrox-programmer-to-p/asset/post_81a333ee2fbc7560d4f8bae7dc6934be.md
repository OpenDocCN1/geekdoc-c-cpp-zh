
> The DTE object model covers more than a hundred object types with more than a thousand methods and properties. DTE is used by macros, add-ins and VSPackages heavily. Chapter 6 provides more information about using DTE in several scenarios.

To have a simple example of using DTE, let's create a new Start Page that lists all available Visual Studio commands and allows the user to execute them. Figure 5-33 shows this Start Page in action.

![](img/82380937858cf194794c233587bd3c1e_224_0.png)

FIGURE 5-33: The Start Page displaying Visual Studio commands

Create a new Start Page project and name it CommandListStartPage. Add the Microsoft.VisualStudio.Shell.Interop.10.0 assembly to the CommandListStartPageControl project. Modify the StartPage.xaml file to rename the MyControl tab's header:

```
<TabItem Header="VS Command List" Style="{DynamicResource StartPage.TabItemStyle}">
<my:MyControl/>
</TabItem>
```

Change the Grid within the MyControl.xaml file to define a ListBox control holding the collection of the Visual Studio commands:

```
<Grid Background="{DynamicResource {x:Static
vsfx:VsBrushes.StartPageBackgroundKey}}"
DataContextChanged="Grid_DataContextChanged">
<Border Margin="20" CornerRadius="10" BorderThickness="3"
BorderBrush="{DynamicResource {x:Static
vsfx:VsBrushes.StartPageSeparatorKey}}">
<DockPanel HorizontalAlignment="Stretch"
VerticalAlignment="Stretch">
<TextBlock Foreground="{DynamicResource
{x:Static vsfx:VsBrushes.StartPageTextBodyKey}}">
<TextBlock DockPanel.Dock="Top" FontSize="18" HorizontalAlignment="Center"
Margin="0,8,0,8">Visual Studio Commands</TextBlock>
<ListBox x:Name="CommandList" HorizontalAlignment="Stretch"
VerticalAlignment="Stretch"
ScrollViewer.VerticalScrollBarVisibility="Auto"
Margin="8" Background="Transparent"
FontSize="14"
Foreground="{DynamicResource
{x:Static vsfx:VsBrushes.StartPageTextBodyKey}}"
MouseDoubleClick="CommandList_MouseDoubleClick" />
</ListBox>
</DockPanel>
</Border>
</Grid>
```

The application logic is defined in the MyControl.xaml.cs file, and it is very straightforward. The Grid_DataContextChanged method catches the moment when the data context is set, and uses it to obtain the list of Visual Studio commands. The CommandList_MouseDoubleClick method executes the selected command. Listing 5-10 shows this simple code-behind file.

## LISTING 5-10: MyControl.xaml.cs (CommandListStartPage)

```
using System;
using System.Windows;
using System.Windows.Controls;
using Microsoft.Internal.VisualStudio.PlatformUI;

namespace CommandListStartPageControl
{
    public partial class MyControl : UserControl
    {
        private dynamic _dte;

        public MyControl()
        {
            InitializeComponent();
        }

        private void Grid_DataContextChanged(object sender,
            DependencyPropertyChangedEventArgs e)
        {
            var context = e.NewValue as DataSource;
            if (context == null) return;
            _dte = context.GetValue("DTE");
            foreach (var command in _dte.Commands)
            {
                if (!string.IsNullOrEmpty(command.Name))
                    CommandList.Items.Add(command.Name);
            }
        }

        private void CommandList_MouseDoubleClick(object sender,
            System.Windows.Input.MouseButtonEventArgs e)
        {
            var command = CommandList.SelectedValue;
            if (command == null) return;
            try
            {
                _dte.ExecuteCommand(command);
            }
            catch (SystemException ex)
            {
                MessageBox.Show(ex.Message);
            }
        }
    }
}
```

Code file [MyControl.xaml.cs] available for download at Wrox.com

> This code uses a new feature of the C# 4.0 language called dynamic binding. This feature allows the compiled program to resolve operations such as method calls, property and index accessors at run-time, and provide late binding to the COM object model. Chapter 10 provides more information about the .NET feature (Dynamic Language Runtime) that makes this behavior possible. Chapter 24 discusses how to use dynamic binding in C#.

The Grid_DataContextChanged method obtains the DTE object through the GetValue method of the DataSource object representing the data context, and immediately stores it into the _dte member that was declared as dynamic. The subsequent foreach cycle uses the Commands collection of DTE to populate the list with the command names.

CommandList_MouseDoubleClick uses the ExecuteCommand method to carry out the command selected in the list. Several commands can be executed only within a specific context (for example, they require a solution to be loaded) or with parameters. The method catches the exceptions coming from the command execution, and shows the related error messages.

## A Few More Points About Start Pages

As you have seen, creating Start Page extensions is really simple with the Custom Start Page Template. You can tailor this page to fit your needs in just a few minutes. Although the samples presented here show only a few aspects of customizing the Start Page, you can add more complex functionality to your extensions.

Here are a few hints about what else you can do with Start Pages:

- Examine the StartPage.xaml file created by the template. Look at how the “Get Started” and “Guidance and Resources” tabs implement their functionality. You can use them as a pattern if you want to create more tabs, thus providing information for your Visual Studio users.
- The “Latest News” tab is a good source to see how Visual Studio displays information coming from RSS feeds.
- Several properties of the DataContext can be modified with the SetValue method.
- If you want to change the layout and appearance of the Start Page, you can do it more radically than you have seen with the ModifiedStartPage sample. Although, you can use your own colors, brushes, and styles, you should use the ones defined by Visual Studio. You can iterate through the content of MergeDictionaries collection in the Application.Current.Resources object to find out which resources can be used.

## CUSTOMIZING THE TOOLBOX

The ancestor of Visual Studio Toolbox was introduced in Visual Basic 1.0, almost 20 years ago. Developers could use it to drag a visual control to the design surface instead of manually typing code to create an instance of that control. Over the years, this original function of the Toolbox did not change. However, it has been improved from release to release. Today, the Toolbox is such a common part of the IDE (like menus, toolbars, and the text editor) that developers use it almost unconsciously.

### A Lap Around the Toolbox

The Toolbox is a dynamic tool window that adapts to the current context of the IDE. It offers components to users that can be utilized to build an application. Most of them are related to UI. It is displayed as a sliding tree control that behaves much like Windows Explorer, but without grid or connection lines. Multiple segments of the Toolbox (tabs) can be expanded simultaneously, and the entire tree scrolls inside the Toolbox window.

Users simply pick up a component from the Toolbox and place it on the design surface, or paste it into the text editor. The following gestures can be used:

- Select a component in the Toolbox with a mouse click. Then move the mouse to the design surface and click at the appropriate location of the surface where you want to place the selected component.
- Drag a Toolbox component with the mouse to the design surface, and place it at the desired location.
- Double-click on a Toolbox component and it will be placed on the design surface at a default location.

There is a special item named Pointer (indicated with a small mouse pointer icon) in each tab or the Toolbox. You cannot drag it to the design surface. Click it if you previously selected a component but you changed your mind and don't want to place it on the design surface.

### Components in the Toolbox

The Toolbox always displays a set of components that can be used in the current context. If you are designing a WPF form, only those components appear on the Toolbox that can be added to WPF forms. When you are creating a web page, the appropriate ASP.NET and HTML controls are offered in the Toolbox, but no others (for example, WPF controls).

The current set of components is determined by the following factors:

- Active document — Each document (source code, form designers, UML diagrams, and so on) has an associated designer entity that provides the design surface with its built-in interactions. This designer can co-operate with the Toolbox and tell which components to offer to the user when any document (or any views belonging to the document) gets the focus.
- Active solution — The solution loaded into Visual Studio has a hierarchy that may contain components that can be put on the Toolbox. The designer behind the active document can negotiate with the Toolbox that certain components in the active solution also must be displayed.

Figure 5-34 shows an example of the Toolbox displayed for the WPF Designer, where the current solution contains several WPF user controls.

![](img/82380937858cf194794c233587bd3c1e_228_0.png)

FIGURE 5-34: Toolbox components when designing a WPF form
