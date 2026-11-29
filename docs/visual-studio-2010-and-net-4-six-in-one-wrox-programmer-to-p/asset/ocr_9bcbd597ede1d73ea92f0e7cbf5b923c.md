```
LISTING 5-3 (continued)

<x:Uid="OpenProject.Button"
    Margin="15,2,0,2"
    Width="Auto"
    Content="Open Project..."
    Style="{DynamicResource StartPage.ProjectCommand.ButtonStyle}"
    Command="{x:Static sp:VSCommands.ExecuteCommand}"
    CommandParameter="File.OpenProject"
    ImageNormal="..\OpenProject.png"
    ImageHover="..\OpenProjectMouseOver.png"
    ImagePressed="..\OpenProjectMouseDown.png">
    <vs:ImageButton.Gesture>
    </Grid>
```

Code file [StartPage.xaml] available for download at Wrox.com

Each command button is defined by a vs:ImageButton type (which is implemented in the Microsoft.VisualStudio.Shell.10.0 assembly and contains a few properties influencing its appearance and behavior. The ImageNormal, ImageHover, and ImagePressed properties name the image resources to be displayed for the specific states of command buttons. In Listing 5-3, only partial paths are indicated. Look in the original StartPage.xaml file for the full resource URIs.

The x:Uid properties define the unique identifiers of buttons that can be used to access them programmatically. Their associated Command is defined so that they execute the Visual Studio IDE Shell command identified by the name in the CommandParameter property. The names used here are exactly the same you can use in the Command Window (View ➤ Other Windows Command Window).

As you see, the context of the Start Page contains properties to check the availability of certain Visual Studio features. For example, the Connect To Team Foundation Server button contains the following binding for its Visibility property:

```
Visibility="{Binding Path=TeamFoundationClientSupported,
    Converter={StaticResource boolToVisibilityConverter}}"
```

Here, the TeamFoundationClientSupported binding flag allows showing or hiding this command button, depending on whether the loaded Visual Studio edition supports Team Foundation integration or not.

# The Recent Projects Definition

The Start Page displays the list of recent projects below the command button definitions, as shown in Figure 5-30.

This list defines a context menu shown in Figure 5-30. This part of the Start Page is defined by the XAML definition shown in Listing 5-4.

![](bbox=[0.655, 0.721, 0.883, 0.892])

FIGURE 5-30: List of Recent Projects