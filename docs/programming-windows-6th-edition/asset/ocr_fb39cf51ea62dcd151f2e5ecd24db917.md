```
<Button Style="{StaticResource AppBarButtonStyle}"
		Content="&#xE184;"
		AutomationProperties.Name="Open"
		Click="OnOpenAppBarButtonClick" />
<Button Style="{StaticResource SaveAppBarButtonStyle}"
		AutomationProperties.Name="Save As"
		Click="OnSaveAsAppBarButtonClick" />
<Button Style="{StaticResource AppBarButtonStyle}"
		Content="&#xE159;"
		AutomationProperties.Name="Save"
		Click="OnSaveAppBarButtonClick" />
<Button Style="{StaticResource AddAppBarButtonStyle}"
		Click="OnAddAppBarButtonClick" />
</StackPanel>
</Grid>
</AppBar>
</Page.BottomAppBar>
</Page>
```

The main Grid has three rows:

+   - for the name of the loaded file (the TextBlock named "filenameText"),
+   - the SplitContainer,
+   - and the status bar at the bottom.

The status bar consists of two TextBlock elements named "statusText" (to indicate possible XAML parsing errors) and "lineColText" (for the line and column of the TabbableTextBox). The Grid is further divided into two columns for the two components of that status bar.

Most of the page is occupied by the SplitContainer, and you'll see that it contains bindings to the Orientation and SwapEditAndDisplay properties of AppSettings. The SplitContainer contains a TabbableTextBox (with bindings to the FontSize and TabSpaces properties of AppSettings) and a RulerContainer (with bindings to ShowRuler and ShowGridLines). All these bindings strongly suggest that the DataContext of BlankPage is set to an instance of AppSettings.

The bottom of the XAML file has the Button definitions for the application bar.

As you might expect, the code-behind file is the longest file in the project, but I'm going to discuss it in various modular sections so the discussion won't be too overwhelming. Here's the constructor, Loaded handler and a few simple methods:

Project: XamarinCruncher | File: BlankPage.xaml.cs (excerpt)

```
public sealed partial class BlankPage : Page
{
	...
	AppSettings appSettings;
```