
Some concepts used in that example have not been covered yet — such as how to write custom activities or waiting on external events; however, we cover these topics later in the chapter.

## CUSTOM ACTIVITIES

So far, you have used activities that are defined within the System.Activities namespace. In this section, you learn how to create custom activities and extend these activities to provide a good user experience at both design time and runtime.

To begin, you create a DebugWrite activity that can be used to output a line of text to the console in debug builds. Although this is a trivial example, it will be expanded to show the full gamut of options available for custom activities using this example. When creating custom activities, you can simply construct a class within a workflow project; however, it is preferable to construct your custom activities inside a separate assembly, because the Visual Studio design-time environment (and specifically workflow projects) will load activities from your assemblies and can lock the assembly that you are trying to update. For this reason, you should create a simple class library project to construct your custom activities within. The code for this example is available in the 04_CustomActivities project.

A simple activity, such as the DebugWrite activity, will be derived directly from the CodeActivity base class. The following code shows a constructed activity class and defines a Message property that is displayed when the activity is executed:

```
using System;
using System.Activities;
using System.Diagnostics;

namespace Activities
{
    public class DebugWrite : CodeActivity
    {
        [Description("The message output to the debug stream")]
        public InArgument<string> Message { get; set; }

        protected override void Execute(CodeActivityContext context)
        {
            Debug.WriteLine(Message.Get(context));
        }
    }
}
```

When a CodeActivity is scheduled for execution, its Execute method is called — this is where the activity actually needs to do something.

In the example, we have defined the Message property, which looks like a regular .NET property; however, its usage inside the Execute method may be unfamiliar. One of the many changes made in Workflow 4 is where state data is stored. Within Workflow 3.x, it was common to use standard .NET properties and store activity state data within the activity itself. The problem with that method was that this storage was effectively opaque to the workflow runtime engine, and so in order to persist a workflow, it was necessary to perform binary persistence on all customized activities and in order to faithfully restore their data.

With Workflow 4, all data is stored outside of the individual activities — so the model here is that in order to get the value of an argument, you ask the context for the value, and in order to set the value of an argument, you provide the new value to the context. In this way, the workflow engine can track changes to state as the workflow executes and potentially stores only the changes between persistence points rather than the entire workflow data.

The [Description] attribute defined on the Message property is used within the property grid in Visual Studio to provide extra information about the property, as shown in Figure 44-8.

![](img/70ec1e507fa16a933b9a183760a019c9_1378_0.png)

## Activity Validation

As it stands, the activity is perfectly usable; however, there are several areas that should be addressed to make this more user-friendly. As you have seen with activities such as the Pick earlier in the chapter, an activity may have some mandatory properties that, when not defined, produce an error glyph on the design surface. To get the same behavior from your activity, you need to extend the code.

![](img/70ec1e507fa16a933b9a183760a019c9_1378_1.png)

When an activity is placed on the design surface, the Designer will look in two places for validation information. The simplest form of validation is to add a [RequiredArgument] attribute to the argument property. If the argument is not defined, the exclamation mark glyph is shown to the right of the activity name, as in Figure 44-9.

![](img/70ec1e507fa16a933b9a183760a019c9_1378_1.png)

If you hover over the glyph, a tooltip is displayed that states “Value for a required activity argument ‘Message’ was not supplied.” This is a compilation error, so you need to define a value for this argument before you can execute your application.

In the case where there are multiple properties that may be related, you can override the CacheMetadata method to add on some extra validation code. This method is called prior to the activity being executed; within it you can check that mandatory arguments are defined and optionally add extra metadata to the passed argument. You can also add extra validation errors (or warnings) by calling one of the AddValidationError overrides on the CodeActivityMetadata object passed to the CacheMetadata method.

Now that you have completed your validation, the next thing to do is to change the rendering behavior of the activity, as the current Designer experience is provided for you, and it could stand to be made more interesting.

## Designers

When an activity is rendered onscreen, it is typical to associate a designer with the activity. The job of the designer is to provide the on-screen representation of that activity, and in Workflow 4 this representation is done in XAML. If you haven’t used XAML before we recommend looking at Chapter 35, “Core WPF,” before continuing.

The design-time experience for an activity is typically created in a separate assembly from the activity itself, as this design experience is unnecessary at runtime. Visual Studio includes an Activity Designer Library project type that is an ideal starting point, as when you create a project using this template you are provided with a default activity designer that you can then alter as appropriate.

Within the XAML for your designer, you can then add anything you wish — including animations, if you so desire. Less is usually more when it comes to user interfaces, and we suggest looking at the preexisting activities in order to get a feel for what is appropriate.

First, we’ll create a simple designer and associate this with the DebugWrite activity. The code that follows shows the template created for you when you add an activity designer to your project (or when you construct a new activity designer library project). Again, this code is available in the 04_CustomActivities solution.

```
<sap:ActivityDesigner x:Class="Activities.Presentation.DebugWriteDesigner" xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation" xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:sap="clr-namespace:System.Activities.Presentation;assembly=System.Activities.Presentation"
xmlns:sapv="clr-namespace:System.Activities.Presentation.View;assembly=System.Activities.Presentation">
<Grid>
</Grid>
</sap:ActivityDesigner>
```

The XAML created simply constructs a grid and also includes some imported namespaces, which may be needed by your activity. Obviously, there is little content within the template, so to begin we add in a label and a text box that will be used to define the message.

```
<Grid>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="Auto"/>
<ColumnDefinition Width="*"/>
</Grid.ColumnDefinitions>
<RowDefinition Height="Auto"/>
<TextBlock Text="Message" Margin="0,0,5,0"/>
<TextBox Text="{Binding Path=ModelItem.Message, Mode=TwoWay}"
Grid.Column="1"/>
</Grid>
```

The XAML here constructs a binding between the Message property of the activity and the text box. Within the designer XAML, you can always reference the activity being designed by using the ModelItem reference.

In order to associate the designer defined above with the DebugWrite activity, you also need to alter the activity and add on a Designer attribute (you can also implement the IRegisterMetadata interface but we don't cover that further in this chapter).

```
[Designer("Activities.Presentation.DebugWriteDesigner, Activities.Presentation")]
public class DebugWrite : CodeActivity
{ ... }
```

Here, we've used the [Designer] attribute to define the link between the designer and the activity. It's good practice to use the string version of this attribute, as that ensures that there is no reference to the design assembly within the activity assembly.

Now when you use an instance of the DebugWrite activity within Visual Studio, you'll see something like Figure 44-10.

![](img/70ec1e507fa16a933b9a183760a019c9_1379_0.png)

The problem with this, however, is the Message property — it's not showing the value defined within the property grid, and if you try to set a value by typing it into the text box, you'll receive an exception. The reason is that you're trying to bind a simple text value to an InArgument<string> type, and in order to do that, you need to use another couple of built-in classes that come with Workflow 4 — the ExpressionTextBox and the ArgumentToExpressionConverter. The full XAML for the designer is now as follows. We have added boldface to the lines that have been added or modified.

```
<sap:ActivityDesigner x:Class="Activities.Presentation.DebugWriteDesigner" xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation" xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:sap="clr-namespace:System.Activities.Presentation;assembly=System.Activities.Presentation"
xmlns:sapv="clr-namespace:System.Activities.Presentation.View;assembly=System.Activities.Presentation"
xmlns:sdc="clr-namespace:System.Activities.Presentation.Converters;"
```
