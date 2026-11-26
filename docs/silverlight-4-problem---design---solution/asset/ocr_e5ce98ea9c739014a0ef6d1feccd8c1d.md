Once you have the class defined, you need to add a new method to populate the ComboBox control with all the available themes. In the following code, the LoadThemeList method creates a new List<ThemeSelector> object and adds new instances of the class using the System.Windows.Controls.Theming object for the Theme property. This method is called in the constructor of the MainPage class so the list is populated and available to the user when the application is run.

```
private void LoadThemeList()
{
    List<ThemeSelector> themes = new List<ThemeSelector>();

    themes.Add(new ThemeSelector { ThemeName = "BubbleCreme",
        Theme = new BubbleCremeTheme() });
    themes.Add(new ThemeSelector { ThemeName = "BureauBlack",
        Theme = new BureauBlackTheme() });
    themes.Add(new ThemeSelector { ThemeName = "BureauBlue",
        Theme = new BureauBlueTheme() });
    themes.Add(new ThemeSelector { ThemeName = "BureauDark",
        Theme = new BureauDarkTheme() });
    themes.Add(new ThemeSelector { ThemeName = "ExpressionDark",
        Theme = new ExpressionDarkTheme() });
    themes.Add(new ThemeSelector { ThemeName = "ExpressionLight",
        Theme = new ExpressionLightTheme() });
    themes.Add(new ThemeSelector { ThemeName = "RainierOrange",
        Theme = new RainierOrangeTheme() });
    themes.Add(new ThemeSelector { ThemeName = "RainierPurple",
        Theme = new RainierPurpleTheme() });
    themes.Add(new ThemeSelector { ThemeName = "ShinyBlue",
        Theme = new ShinyBlueTheme() });
    themes.Add(new ThemeSelector { ThemeName = "ShinyRed",
        Theme = new ShinyRedTheme() });
    themes.Add(new ThemeSelector { ThemeName = "TwilightBlue",
        Theme = new TwilightBlueTheme() });
    themes.Add(new ThemeSelector { ThemeName = "WhistlerBlue",
        Theme = new WhistlerBlueTheme() });

    ThemeList.ItemsSource = themes;
}
```

Code snippet MainPage.xaml.cs located in the DynamicStylingExample project

With the ComboBox populated you now simply need to handle the SelectionChangedEvent and switch the currently displayed theme. In the following code, the selected theme is extracted from the ComboBox selection. Next, the Content property is set to a new instance of the Controls object that contains all of the Silverlight controls that need to be themed in this application. Finally, the existing Controls object is removed from the visual tree and the new themed version of the Controls object is added in its place. This process is repeated every time the user selects a new theme.

```
private void ThemeSelectionChanged(object sender,
    SelectionChangedEventArgs e)
{
    ContentControl theme = (sender as ComboBox).SelectedItem as
        ThemeControl.Theme;
    theme.Content = new Controls();

    MainPanel.Children.RemoveAt(1);
```