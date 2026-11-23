
![](img/855329d412afe94041d9d66af91073f1_712_0.png)

### FIGURE 18-2

After the application is created you will see several things you are accustomed to in Visual Studio, and many new options. The following sections describe the various parts of the user interface.

## Projects and Solutions Tab

One of the greatest things about the integration between Blend and Visual Studio is that both use the same project and solution files, thus enabling both a designer and a developer to work in the same project. If you aren't working with a designer, you can seamlessly switch between Visual Studio and Blend to edit the same project files. In Visual Studio you can simply right-click a file in your solution explorer and click Edit in Expression Blend. Or, in Expression Blend you can right-click a file and select Edit in Visual Studio.

Just like in Visual Studio, you have a Projects window, but by default it is in the top-left corner, rather than the top-right corner in Visual Studio. Figure 18-3 shows the default view of the Projects window with a new Silverlight application loaded.

![](img/855329d412afe94041d9d66af91073f1_712_1.png)

### FIGURE 18-3

## Blend's Toolbox and the Assets Tab

One of the first things you will want to do is add controls to your design surface. Blend actually has two windows for finding controls. One is the Toolbox, which is very similar to Visual Studio's Toolbox except that it shows only one column of controls; these are the most common controls. If you have ever used Adobe Photoshop it will remind you more of that application's Toolbox than the one in Visual Studio. The other way to access controls is via the Assets window, which shows controls by category and enables you to search by control name. This search feature is tremendously useful when you have large projects with hundreds of user controls and you want to find one quickly. Figure 18-4 shows both the Toolbox and the Assets window.

## Design Surface

Visual Studio and Expression Blend also share a similar design surface. The design surface is the area onto which you can drag your controls. For example, you can drag a Button control onto the design surface from the Toolbox or the Assets window. Just as in Visual Studio, you can drag any control to any location on the layout.

Before delving too deeply into the design surface, drag a few controls onto it. For this example, you’ll build a simple login screen by dragging two TextBlocks, a TextBox, a PasswordBox, and a Button onto the design surface. Position your controls as shown in Figure 18-5.

![](img/855329d412afe94041d9d66af91073f1_713_0.png)

### FIGURE 18-4

![](img/855329d412afe94041d9d66af91073f1_713_1.png)

### FIGURE 18-5

Three buttons in the top-right corner of the design surface are very similar to the design surface in Visual Studio, and enable you to select the view of the design surface. The top button is the Design button, and when this button is selected it will show the visual design of your control. The next button is the XAML view, and when this button is selected it will show the XAML view of the control. The last button is the Split view, which shows both the Design view and the XAML view. This is the default view in Visual Studio.

In the bottom-left corner of the design surface are a few buttons that enable you to adjust the view and how the design surface reacts. The first button, and one of the most useful, is the Zoom button. Unlike the zoom in Visual Studio, you can actually use your mouse wheel to zoom in on and out of a control. This is very helpful when you are laying out a lot of controls and fine-tuning their placement.

The next button on the bottom is the fx button, which will turn off any effects you have applied to any controls. You will sometimes find this necessary when you have a large number of controls that have different effects applied and you want to return to the raw design.

The next three buttons on the bottom all relate to the gridline placement options. The first button will make the gridlines visible or hidden — previously, in Visual Studio you had to use the Options menu to turn this feature on and off. The next button enables you to turn on gridline snapping. This is great if you want most items to be consistently spaced or similarly aligned.

The design surface also has a number of visual cues that indicate when controls are placed in alignment with each other or spaced as desired. This is great for creating controls of the same height or horizontally aligning them. These suggestions are very subtle, and most you will not notice until you drag a control around; and most of them you will use without even realizing. Microsoft has outdone itself in making Blend the ideal layout tool for both WPF and Silverlight.

The last button on the bottom will hide and show annotations that are placed on your controls. Annotations are covered in more detail later in this chapter.

## Objects and Timeline

One of the greatest things about Blend is the Objects and Timeline window. This window provides you with a visual insight into the hierarchy of your XAML, as well as giving you insight into the animation timeline. Figure 18-6 shows a basic hierarchy of the login control you created earlier.

While this login control is very simple, the information provided here offers some great insight into what is going on in the XAML. Here is the XAML for the same control:

```
<UserControl
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    x:Class="ProVB_ExpressionBlend.MainPage"
    Width="640" Height="480"
    Background="White">
    <Grid x:Name="LayoutRoot" Background="White">
    <TextBlock HorizontalAlignment="Left" VerticalAlignment="Top" Text="User Name:"
    TextWrapping="Wrap" Margin="130,85,0,0"/>
    <TextBlock HorizontalAlignment="Left" Margin="130,119,0,0"
    TextWrapping="Wrap" Text="Password:" VerticalAlignment="Top"/>
    <TextBox HorizontalAlignment="Left" Height="23" Margin="204,82,0,0"
    TextWrapping="Wrap" Text="TextBox" VerticalAlignment="Top" Width="120"/>
    <PasswordBox VerticalAlignment="Top" Margin="204,111,260,0"
    HorizontalAlignment="Left" Width="120"/>
    <Button Content="Login" Margin="236,141,0,0"
    VerticalAlignment="Top" Height="75"/>
    </Grid>
</UserControl>
```

![](img/855329d412afe94041d9d66af91073f1_714_0.png)

Although it is important to dig into the XAML and truly understand it, sometimes you just need a visual representation of a control's hierarchy. This is what the Objects and Timeline window provides.

Sometimes when designing a complex control you need to hide or show controls just at design time, perhaps because you have several controls or graphics overlapping and need to get to one of the controls in the background. The Objects and Timeline window enables you to hide controls by clicking the eye icon to the right of the controls. When you change a control to be hidden at design time, Blend will add the following as a parameter to the actual XAML of the control:
d:Timestamp="true"

While this does change your XAML, it does not change the runtime experience of the control. Therefore, if you have the control hidden at design time but have the Visibility set to visible, the control will still show when you run the application. This can be confusing because this setting is not a runtime setting.

Next to the eye icon you will see a little circle with which you can lock the position of the control. This is great when you have a number of controls you may want to move at once while keeping one in place, or you want to avoid accidentally moving the control.

The other main feature of the Objects and Timeline window is, you guessed it, the timeline. This is where you can add storyboard animations to your control by adding key frames for placement. You can see an example blank storyboard in Figure 18-7.

![](img/855329d412afe94041d9d66af91073f1_715_0.png)

### FIGURE 18-7

While the timeline feature opens a whole other world for the designer, it is a world that many developers will shy away from. It is also a complex topic requiring a complete book of its own, so we will not dive any deeper into this feature.

## States

The next window in the top left is the States window. This window provides two major functions: the capability to edit the state of an existing control and the capability to add custom states to your own controls. Later in this chapter we will go into much more detail about editing states and customizing states. For example, Figure 18-8 shows some of the basic visual states with editing a button.

While all of the controls that ship with Silverlight have basic states, such as MouseOver and Disabled, some have more complex states, such as Invalid and Valid, which interact with the validation features of Silverlight. Later in this chapter you will learn how to both customize existing controls and create your own controls.

![](img/855329d412afe94041d9d66af91073f1_715_1.png)

### FIGURE 18-8
