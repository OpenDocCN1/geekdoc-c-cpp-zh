Now you need to set the Navigation property from a page where the NavigationPage is available—the code-behind file of the MainPage (code file BooksApp/Views/MainPage.xaml.cs):

```
[XamlCompilation(XamlCompilationOptions.Compile)]
public partial class MainPage : TabbedPage
{
    public MainPage ()
    {
        InitializeComponent ();

        (Application.Current as App).AppServices
            .GetService<Xamarin.InitializeNavigationService> ()
            .SetNavigation (navigationPage .Navigation);
    }
}
```

# LAYOUT

The About page uses the Grid and StackLayout controls to arrange its children. The Grid control allows defining rows and columns—as you do with the UWP Grid control—with auto, star, and fixed sizing (code file BooksApp/Views/AboutPage.xaml):

```
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:BookAppX.Views.AboutPage">
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="*" />
        </Grid.RowDefinitions>
        <StackLayout BackgroundColor="{StaticResource Resource Accent}">
            VerticalOptions="FillAndExpand" HorizontalOptions="Fill">
            <StackLayout Orientation="Horizontal" HorizontalOptions="Center">
                VerticalOptions="FillAndExpand" HorizontalOptions="FillAndExpand">
                ContentView Padding="0, 40, 0, 40" VerticalOptions="Center"
                    Image Source="xamarin_logo.png" VerticalOptions="Center"
                    HeightRequest="64">
                    <Image.Source>
                        <FileImageSource FileTypeArguments="{ImageSource}">
                            <On Platform="UWP" Value="Assets/xamarin_logo.png" />
                        </OnPlatform>
                    </Image.Source>
                </Image>
            </ContentView>
        </StackLayout>
    </StackLayoutView>
</StackLayout>
<ScrollView>
    <StackLayout Orientation="Vertical" Padding="16, 40, 16, 40" Spacing="10">
        <Label FontSize="22">
            <Label.FormattedText>
                <FormattedString>
                    <Span Text="AppName"
                          FontAttributes="Bold" FontSize="22" />
                    <Span Text=" " />
                    <Span Text="1.0" />
                    <Span ForegroundColor="{StaticResource LightTextColor}" />
                    <FormattedString.Spans>
                </FormattedString>
            </Label.FormattedText>
        </Label>
    </StackLayout>
</ScrollView>
</ContentPage>
```