
```
{
    Branches =
    {
        new PickBranch
        {
            Variables = ( roomName, width, depth ),
            Trigger = receiveRoomInfo,
            Action = new WriteLine { Text = "Room Info Received" },
        },
        new PickBranch
        {
            Trigger = receiveDetailsComplete,
            Action = new Sequence
            {
                Activities =
                {
                    new Assign<bool>
                    {
                        To = new OutArgument<bool>(finished),
                        Value = new InArgument<bool>(true)
                    },
                    new WriteLine { Text = "Finished" }
                }
            }
        }
    }
}
```

Here, the While defines a Condition that evaluates the value of the finished variable. The Condition property is defined as an Activity<bool>, so the ExpressionServices helper class is used to convert the variable expression into an activity.

The Pick contains two branches, and the Trigger activity of each branch is what we are waiting for in order to execute the Action activity. Building workflows in code is somewhat long-winded; however, we believe it’s easier to see what is going on when you are learning Workflow 4 than using XAML-based workflows. You might disagree!

## Hosting the Designer

Often one wishes to save the best till last. We’d rather not break with tradition, so that’s what we’ve done with this chapter. The Workflow Designer that is used within Visual Studio can also be hosted within your own application, allowing your end users to create their own workflows without a copy of Visual Studio in sight. This is, we believe, the best feature of Workflow 4 by far. Traditional application extension mechanisms always require some form of developer—either to write an extension DLL and plug it into the system somewhere, or by writing macros or scripts. Windows Workflow allows end users to customize an application simply by dragging and dropping activities onto a design surface.

Rehosting the designer in Workflow 3.x was not for the faint-hearted; however, in Workflow 4 it becomes almost trivial. The Designer itself is a WPF control, so we’ll use a WPF project as the main application. The code for this example is available in the 08_DesignerRehosting project.

The first thing we need to do is to include the window assemblies, and then we need to define the main window XAML. We always use the Model-View-ViewModel (MVVM) pattern when constructing WPF user interfaces, as it simplifies the coding and also ensures that we can drape different XAML over the same view model if necessary. The XAML for the main window is as follows:

```
<Window x:Class="HostApp.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MainWindow">
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="*"/>
    </Grid.RowDefinitions>
    <Menu IsMainMenu="True">
        <MenuItem Header="_File">
            <MenuItem Header="_New" Command="{Binding New}"/>
            <MenuItem Header="_Open" Command="{Binding Open}"/>
            <MenuItem Header="_Save" Command="{Binding Save}"/>
            <Separator/>
            <MenuItem Header="_Exit" Command="{Binding Exit}"/>
        </MenuItem>
        <MenuItem Header="_Workflow">
            <MenuItem Header="_Run" Command="{Binding Run}"/>
        </MenuItem>
    </Menu>
    <Grid Grid.Row="1">
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="*"/>
            <ColumnDefinition Width="4*"/>
        </Grid.ColumnDefinitions>
        <ContentControl Content="{Binding Toolbox}" />
        <ContentControl Content="{Binding DesignerView}" Grid.Column="1"/>
        <Grid Grid.Column="1">
            <Grid.RowDefinitions>
                <RowDefinition Height="*"/>
                <RowDefinition Height="4*"/>
            </Grid.RowDefinitions>
            <ContentControl Content="{Binding PropertyInspectorView}" Grid.Row="0"/>
        </Grid>
    </Grid>
</Grid>
</Window>
```

code download 08_DesignerRehosting

It is a fairly simple layout with a main menu and then a grid that defines placeholders for the toolbox, designer, and property grid. You’ll notice that everything is bound, including the commands.

The ViewModel we’ve created consists of properties for each of the main UI elements — those being the Toolbox, Designer, and Property Grid. In addition to these properties there are also properties for each command, such as New, Save, and Exit.

```
public class ViewModel : BaseViewModel
{
    public ViewModel()
    {
        // Ensure all designers are registered for inbuilt activities
        DesignerMetadata.Register();
    }

    public void InitializeViewModel(Activity root)
    {
        _designer = new WorkflowDesigner();
        _designer.Load(root);

        this.OnPropertyChanged("DesignerView");
        this.OnPropertyChanged("PropertyInspectorView");
    }

    public UIElement DesignerView
    {
        get { return _designer.View; }
    }
}

public UIElement PropertyInspectorView
{
    get { return _designer.PropertyInspectorView; }
}

private WorkflowDesigner _designer;
```

To begin, the ViewModel class derives from BaseViewModel — this base class is one that we use every time we construct a view model, as it provides an implementation of INotifyPropertyChanged. It comes from a set of snippets written by Josh Twist and available on www.thejoyofcode.com.

The constructor ensures that the metadata for all of the built-in activities is registered — without this call, none of the type specific designers will show up on the user interface. Within the InitializeViewModel method, we then construct an instance of the Workflow Designer and load an activity into it. The WorkflowDesigner class is curious in that once you’ve loaded one workflow into it, you cannot load another, so we re-create this class whenever a new workflow is created.

The last thing that the InitializeViewModel method does is to call the property change notification function to indicate to the user interface that both the DesignerView and PropertyInspectorView are updated. As the UI is bound to these properties, they will be required and will load the new values from the new Workflow Designer instance.

The next part of the user interface that needs to be created is the toolbox. In Workflow 3.x you had to construct this control yourself; however, in Workflow 4 there is a ToolboxControl, which is trivially easy to use.

```
public UIElement Toolbox
{
    get
    {
        if (null == _toolbox)
        {
            _toolbox = new ToolboxControl();

            ToolboxCategory cat = new ToolboxCategory
            ("Standard Activities");
            cat.Add(new ToolboxItemWrapper(typeof(Sequence),
            "Sequence"));
            cat.Add(new ToolboxItemWrapper(typeof(Assign), "Assign"));
            _toolbox.Categories.Add(cat);

            ToolboxCategory custom = new ToolboxCategory
            ("Custom Activities");
            custom.Add(new ToolboxItemWrapper(typeof(Message),
            "MessageBox"));
            _toolbox.Categories.Add(custom);
        }

        return _toolbox;
    }
}
```

Here, we construct the toolbox control, then add two toolbar items to the first category and one toolbar item to a second category. The ToolboxItemWrapper class is used to simplify the code needed to add a given activity to the toolbox.

With that code in place, we have a functioning application — well almost. All we need to do now is wire up the viewModel with the XAML. This is done in the constructor for the main window.

```
public MainWindow()
{
    InitializeComponent();

    ViewModel vm = new ViewModel();
    vm.InitializeViewModel(new Sequence());
    this.DataContext = vm;
}
```

Here, we construct the view model, and, by default, add in a Sequence activity so that something is displayed onscreen when the application runs. Figure 44-15 shows what the screen looks like if you run the application at this point.

![](img/70ec1e507fa16a933b9a183760a019c9_1396_0.png)

## FIGURE 44-15

The only part missing now is some commands. We use a DelegateCommand class to write ICommand-based commands for WPF, as then we find the code in the view model is easy to understand. The commands are fairly trivial to implement, as is evident by the New command shown here:

```
public ICommand New
{
    get
    {
        return new DelegateCommand(() =>
        {
            InitializeViewModel(new Sequence());
        });
    }
}
```

This command is bound to the New menu item, so when that is clicked the delegate is executed, and in this instance that simply calls the InitializeViewModel method with a new Sequence activity. Because this method also raises the property change notification for the designer and the property grid, these are updated, too.

The open command is a little more involved but not much:

```
public ICommand Open
{
    get
    {
        return new DelegateCommand(() =>
```
