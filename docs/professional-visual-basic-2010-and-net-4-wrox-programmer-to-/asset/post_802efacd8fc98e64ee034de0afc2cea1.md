
![](img/855329d412afe94041d9d66af91073f1_689_0.png)

## FIGURE 17-12

During Step 2 of the project, that button was “conveniently” located in the custom title bar. What might not be obvious as you look at a black-and-white copy of Figure 17-12 is that the background of the control is in fact covered by ButtonBrowse. ButtonBrowse now needs to be within the control, and the goal is to still keep it from covering the screen real estate available to the image. As strange as it sounds having the button over the full control display allows you to minimize its display impact by covering it with the image and removing its explicit visual presence. The key takeaway as you look within the following updated XAML is that the Image control is now the button’s content:

```
<UserControl x:Class="ImageRotator"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="300"
    <UserControl.Resources>
    <EllipseGeometry x:Key="RoundPanel" Center="36, 36"
    RadiusX="34" RadiusY="34"></EllipseGeometry>
    </UserControl.Resources>
    <Grid Name="Grid1" MinWidth="100" MinHeight="100"
    <Button Name="BrowseButton" ...
    Width="{Binding ElementName=ImageName, Path=Width}" Name="ButtonBrowse" >
    <Image Margin="0,0,0,0" Name="Image1" Stretch="Uniform" />
    </Button>
    <StackPanel Background="Transparent" VerticalAlignment="Center"
    Margin="0,0,0,25" Height="75" Name="StackPanelNext">
    HorizontalAlignment="Right" Width="75"
    Clip="(StaticResource EllipseClipGeometry)"
    VerticalAlignment="Center" HorizontalAlignment="Stretch"
    Height="75" Width="75" Visibility="Hidden"
    <Image Margin="0,0,0,0" Stretch="Fill"
    Source="/Resources/RightArrow.jpg"/></Image>
    </StackPanel>
    <StackPanel Background="Transparent" VerticalAlignment="Center"
    Margin="25,0,0,0" Height="75" Name="StackPanelPrev"
    HorizontalAlignment="Left" Width="75"
    Clip="(StaticResource EllipseClipGeometry)"
    Button HorizontalAlignment="Left"
    VerticalAlignment="Center" Name="ButtonPrev"
    Height="75" Width="75" Visibility="Hidden"
    <Image Margin="0,0,0,0" Stretch="Fill"
    Source="/Resources/LeftArrow.jpg"/></Image>
    </StackPanel>
    </Grid>
    </UserControl>
```

Code snippet from ImageRotator.xaml

The preceding XAML should look familiar. The main differences from the last time we looked at this code as part of the MainWindow class are the changes related to the user control declaration and to ButtonBrowse.

In terms of the UserControl, it has several attributes that should be very familiar in terms of class and namespace definitions. One which may not be familiar is the one labeled mc and associated with markup compatibility. This library is also used within the attributes of the user control declaration. mc:Ignorable="d" indicates that attribute values which are namespaced within the "d" namespace can be ignored when processing this XAML.

DesignHeight and DesignWidth are two attributes prefixed with d:. In this context it should be relatively clear what is occurring. We are introducing the idea that when designing this user control, it is useful to have a visible design surface. However, at deployment, this user control should be sized to the needs of the containing object. Since the design surface has no containing object, this could cause an issue because the design width would default to 0. The only way to prevent that would be to introduce an element to force a size on the user control, and of course that would carry forward into the deployment and affect use of the control.

What mc:Ignorable provides is a way within XAML to describe aspects of the UI that are specific to design time. That way, at runtime it isn't necessary to remember to remove these attributes; instead they are ignored.

In addition to the elements used to define the new user control class, the other change of interest involves ButtonBrowse. As noted, ButtonBrowse is now included in the same display area as the image. You'll note that the button's height and width are now data bound, as explained in more detail shortly.

Before discussing data binding and leaving the majority of this XAML behind, notice how the image has been placed as the content of the button. Placing the image into the button's content allows the code to leverage the built-in command routing of WPF. When someone clicks on the image, the image doesn't handle the Click event. It is therefore passed to the UI element layered below the image, the button. The button, of course, handles the Click event. Thus, unlike the days of Windows Forms, when you would attach the image to the button which had some knowledge about using an image as its surface, in WPF the button is blissfully unaware that an image is acting as its content. However, this decoupling of the image from the button leaves a gap in relation to the sizing of the button, and that's where data binding the button's height and width to those of the image comes in.

## Data Binding in WPF

WPF includes significant support for binding, whether it is between controls or to a data source. Binding to a source is a very declarative method for associating an external value with a control. Because you specify what is bound, if the bound item changes, then WPF knows to automatically reflect that change in your control. Thus, you aren't managing state and attempting to track changes; that becomes part of the "plumbing" and you can just expect it to work.

In order to manage some of the complexity of data binding, this chapter looks at binding between controls, the use of dependency properties, and then binding to external data sources.

## Binding between WPF Controls

As noted in the updated XAML for the ImageRotator control, the size of ButtonBrowse has been bound to the size of the control Image1. Control Image1 conveniently is the contents of ButtonBrowse, which creates an interesting dependency when you think about it. However, the size of the image is constrained by the available space within the control's display area and the scaling of the image being displayed. Thus, if the control is sized at 300x300 and an image is loaded, the control will compute its scale based on the available space. For an image which has a greater height than width, that might be 250x300. Notice how all of this is handled automatically.

In the past your next step would have been to detect that the Image control changed size, communicating this size change to the button to keep it "hidden" behind the image. The code would also need to capture when a new image was loaded, since this would result in resizing the image and another notification to the button. To this also add another notification each time the control was resized, etc. In other words, you would be attempting to ensure that your plumbing captured every change in the Image control's size.

With WPF you can simply associate the height of the button with the same value that the Image control is using for its height, and step back. It doesn't matter how or when the Image control changes size; when the height changes, it changes for both controls. The same is done for the Width property and that's it; no custom code, no custom event — nothing.

The form used in the ButtonBrowse control is what might be called an inline format for binding:

```
<Button Height="{Binding ElementName=Image1, Path=Height}"
Width="{Binding ElementName=Image1, Path=Height}" Name="ButtonBrowse" >
```

Notice that the Height and Width properties remain as attributes of the Button's XML node. This method is convenient when you have only a couple of properties to bind. A second method for binding is discussed later in the chapter.

Binding between controls is, of course, not the only form of binding; nor are you limited to binding to just another named control. In fact, in some cases it's not realistic to bind to a named control. For example, if you are working with a data grid, you'll want to bind to the current row, and that implies an associative binding. In that case you want to use a RelationalSource binding so that you can indicate that the row associated with your control in the data grid is the one to which you are binding. That row won't have a name, just a direct parent relationship. Keep in mind that this example shows only one set of binding parameters; several others are available in order to support the disparate needs of different requirements.

In terms of limitations, you can bind to any object that inherits from DependencyObject. This class is in the class hierarchy for all of the controls in the System.Windows.Controls namespace. It can also be in the class hierarchy of your own custom classes. However, your property also needs to be implemented as a dependency property, the subject of the next section.

## Dependency Properties

Not all properties are dependency properties, but any property used where the design allows for data binding is typically implemented as a dependency property. For the purposes of this chapter, it's only necessary to
