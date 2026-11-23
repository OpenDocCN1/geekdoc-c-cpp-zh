```
rootFrame.NavigationFailed += OnNavigationFailed;
Window.Current.Content = rootFrame;
}
return rootFrame;
}
```

The change of the OnLaunched method is shown here. Contrary to the OnShareTargetActivated, this method navigates to the MainPage:

```
protected override void OnLaunched(LaunchActivatedEventArgs e)
{
    Frame rootFrame = CreateRootFrame();
    if (!e.PrelaunchActivated)
    {
        if (rootFrame.Content == null)
        {
            rootFrame.Navigate(typeof(MainPage), e.Arguments);
        }
        Window.Current.Activate();
    }
}
```

The ShareTargetPage contains controls where the user can see information about the data shared, such as the title and description, and a combo box that shows the available data formats the user can select (code file SharingData/ShareTarget/ShareTargetPage.xaml):

```
<StackPanel Orientation="Vertical">
    <TextBlock Header="Title" IsReadOnly="True" />
    <TextBox Text="{x:Bind ViewModel.Title, Mode=OneWay}" Margin="12" />
    <TextBlock Header="Description" IsReadOnly="True" />
    <TextBox Text="{x:Bind ViewModel.Description, Mode=OneWay}" Margin="12" />
    <ComboBox Header="Format" ItemsSource="{Binding Source={StaticResource ShareFormats}, Mode=OneWay}" SelectedItem="{Binding SelectedFormat, Mode=TwoWay}" Margin="12" />
    <Button Content="Retrieve Data, Mode=OneTime" Margin="12" Click="{x:Bind ViewModel.RetrieveData, Mode=OneTime}" />
    <TextBlock Header="Report Complete" />
    <TextBox Text="{x:Bind ViewModel.ReportCompleted, Mode=OneTime}" Margin="12" />
    <TextBlock Header="IsReadOnly=True" />
    <TextBox Text="{x:Bind ViewModel.IsReadOnly=True, Mode=OneTime}" Margin="12" />
    <TextBlock Header="IsReadOnly=True" />
    <TextBox Text="{x:Bind ViewModel.IsReadOnly=True, Mode=OneTime}" Margin="12" />
    <TextBlock Header="IsReadOnly=True" />
    <TextBox Text="{x:Bind ViewModel.IsReadOnly=True, Mode=OneTime}" Margin="12" />
</StackPanel>
```

In the code-behind file, a ShareTargetPageViewModel is assigned to the ViewModel property. In the XAML, code earlier, this property is used with compiled binding. Also, with the OnNavigatedTo method, the ShareTargetPageViewModel is activated passing a ShareOperation object to the Activate method (code file SharingTarget/ShareTargetPage.xaml.cs):

```
public sealed partial class ShareTargetPage : Page
{
    public ShareTargetPage() => InitializeComponent();
    public ShareTargetPageViewModel ViewModel { get; } =
        new ShareTargetPageViewModel();
    protected override void OnNavigatedTo(NavigationEventArgs e)
    {
        ViewModel.Activate(e.Parameter as ShareOperation);
        base.OnNavigatedTo(e);
    }
}
```