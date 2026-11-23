
## DATABINDING FUNCTION

```
private void LoadDerbyNames()
{
    var derbyNamesCollection = new DataServiceCollection<DerbyName>(context);
    DerbyNamesList.ItemsSource = derbyNamesCollection;
    derbyNamesCollection.LoadCompleted += coll_LoadCompleted;
    var derbyNamesQuery = "/DerbyNames";
    derbyNamesCollection.LoadAsync(new Uri(DerbyNamesQuery, UriKind.Relative));
}
```

Calling the LoadDerbyNames function from your page's Load function results in the UI depicted in Figure 8-17.

## Leagues

Each derby team belongs to a league. The entity for League is similar to the DerbyNames entity, and will make it easy to bind from. The following code block shows an example of a single entry of the Leagues type.

```
<entry>
    <id>http://localhost:1132/DerbyNames.svc/Leagues(1)</id>
    <title type="text"></title>
    <updated>2012-04-17T20:00:29Z</updated>
    <author>
        <name />
    </author>
    <link rel="edit" title="League" href="Leagues(1)" />
    <category
        term="DerbyNamesModel.League" scheme=
        "http://schemas.microsoft.com/ado/2007/08/dataservices/scheme"
    />
    <content type="application/xml">
        <m:properties>
            <d:LeagueId m:type="Edm.Int32">1</d:LeagueId>
            <d:LeagueName m:type="Edm.String">Roller Kitties</d:LeagueName>
            <d:City m:type="Edm.String" />
            <d:StateProvince m:type="Edm.String" />
            <d:CountryCode m:type="Edm.String" />
            </m:properties>
        </content>
    </entry>
```

This time you will be using the LeagueName property only.

```
<controls:PanoramaItem Headers="leagues">
    <ListBox x:Name="DerbyNamesLeaguesList" Margin="0, 0, -12, 0" ItemsSource="{Binding}">
        <ListBox.ItemTemplate>
            <DataTemplate>
                <StackPanel Margin="0,0,0,17" Width="432">
                    <TextBlock Text="{Binding LeagueName}"
                    TextWrapping="Wrap" Margin="12,-6,12,0"
                    Style="{StaticResource PhoneTextExtraLargeStyle}" />
                </StackPanel>
            </DataTemplate>
        </ListBox.ItemTemplate>
    </ListBox>
</controls:PanoramaItem>
```

![](img/a2ee65fa12dec630c30eee1873b57f84_272_0.png)

FIGURE 8-17: Panorama Item

Using effectively the same function for pulling leagues instead of derby names, you bind to the DerbyLeaguesList ListBox.

```
private void LoadLeagues()
{
    var derbyLeagueCollection = new DataServiceCollection<League>(context);
    DerbyLeaguesList.ItemsSource = derbyLeagueCollection;
    derbyLeagueCollection.LoadCompleted += coll_LoadCompleted;
    var query = from l in context.League
                select l;
    derbyLeagueCollection.LoadAsync(query,
        new Uri(DerbyLeaguesQuery, UriKind.Relative));
}
```

Calling the LoadLeagues function from your page's Load function results in the following UI being displayed in the second panorama item (Figure 8-18).

![](img/a2ee65fa12dec630c30eee1873b57f84_273_0.png)

FIGURE 8-18: Binding to leagues

## DISTRIBUTION

To distribute applications in the App Hub you must create a developer account at https://users.create.msdn.com/Register. Registration costs $99 per year and allows you to:

- Make free, paid, or ad-funded apps and games.
- Submit unlimited paid apps to Windows Phone Marketplace.
- Submit up to 100 free apps to Windows Phone Marketplace; additional submissions are $19.99 USD per submission.
- Expand your reach with worldwide distribution and trial options.

Additionally, all apps are content and code-certified.

Figure 8-19 shows the site for creating a Microsoft Developer account. Note that the Student account type has specific requirements.

Microsoft DreamSpark (http://www.dreamspark.com/Product/Product.aspx?productid=26) is a program for students, and gives them a free App Hub account.

Submitting your application to the App Hub is a five-step process. First, you upload your compiled application XAP file. The XAP file is the binary for your application that will be pushed to the phone. To do this you must have a unique name for your application, you must select whether this application is being released to the public or simply being distributed to the App Hub for a private beta test, and you need to specify a version for your app. Next, you must provide an application description (this includes category of app, keywords, detailed description, languages supported, and art assets). Third, you set up your price and select what markets you want to distribute your application in. Next, you provide test information so that the developer in charge of approving your app understands the use cases.

![](img/a2ee65fa12dec630c30eee1873b57f84_274_0.png)

FIGURE 8-19: App Hub registration

Finally, you choose your publishing options (as soon as approved, as soon as approved but hidden, manual publish). You then submit your application for certification.

## OTHER USEFUL WINDOWS PHONE THINGS

This section covers persisting data locally, the different types of notifications you can use to interact with your users, the usage of the sensors of the device, and using external resources to improve the quality of your application.

## Offline Storage

Windows Phone 7 has the System.IO.IsolatedStorage namespace to handle persisting data between application runs. Isolated storage is application-specific storage on the device filesystem.

The simplest means of implementing an isolated storage solution in Windows Phone is to leverage your PhoneApplicationService's state-based events. Launching and Activated handle application load and resume from tombstone, respectively. Closing and Deactivated handle application exit and tombstone, respectively. Making sure that your application loads your isolated storage instance on Launch and Activate, and saves on Close and Deactivate, gives you tremendous capability with little effort.

The following code persists a unique identifier to be passed to a web service as part of an authentication token. You first need to declare the property for the unique identifier in your App.xaml.cs (your application's code behind file):

```
public partial class App : Application
{
    public Guid UserAuthToken { set; get; }
}
```

Then you need to add calls in your events to the respective Load and Save functions:

```
private void Application_Launching(object sender, LaunchingEventArgs e)
{
    BindPersistentDataFromIsolatedStorage();
}
```

```
private void Application_Activated(object sender, ActivatedEventArgs e)
{
    BindPersistentDataFromIsolatedStorage();
}
```

```
private void Application_Deactivated(object sender, DeactivatedEventArgs e)
{
    SavePersistentDataToIsolatedStorage();
}
```

```
private void Application_Closing(object sender, ClosingEventArgs e)
{
    SavePersistentDataToIsolatedStorage();
}
```

You then need to use isolated storage in the respective Load and Save functions:

```
private void BindPersistentDataFromIsolatedStorage()
{
    IsolatedStorageSettings appSettings = IsolatedStorageSettings.ApplicationSettings;
    Guid authToken;
    if (settings.TryGetValue<Guid>("authtoken", out authToken))
    {
        UserAuthToken = new Guid(authToken);
    }
}
```

```
private void SavePersistentDataToIsolatedStorage()
{
    IsolatedStorageSettings appSettings = IsolatedStorageSettings.ApplicationSettings;
    if (UserAuthToken is Guid)
    {
        appSettings["authtoken"] = (UserAuthToken as Guid).ToString();
        appSettings.Save();
    }
}
```

## Windows Phone 7 Isolated Storage Explorer

Available on CodePlex, the Isolated Storage Explorer includes a WPF desktop application and a Visual Studio plug-in to allow developers to manage data held in isolated storage on the device. By adding a reference to the Isolated Storage Explorer Assembly and adding a command in your application launching event you get a per-app instance treating your isolated storage like a folder in Windows.

## Notifications

Setting up notifications for Windows Phone 7 is a multistage process. First you must build up a push channel to receive communications within your app. Creating that push channel provides you with a Service URI to post data to. Posting data in specific formats determines what type of message will be displayed to the client app.

```
private void EnablePushNotifications()
{
    HttpNotificationChannel pushChannel =
    HttpNotificationChannel.Find(channelName);
    if (pushChannel == null)
    {
        pushChannel = new HttpNotificationChannel(channelName);

        pushChannel.ChannelUriUpdated += PushChannel_ChannelUriUpdated;
        pushChannel.ErrorOccurred += PushChannel_ErrorOccurred;
        pushChannel.ShellToastNotificationReceived += PushChannel_ShellToastNotificationReceived;
        pushChannel.HttpNotificationReceived += PushChannel_HttpNotificationReceived;
        pushChannel.Open();

        pushChannel.BindToShellToast();
        pushChannel.BindToShellTile();
    }
    else
    {
        pushChannel.ChannelUriUpdated += PushChannel_ChannelUriUpdated;
        pushChannel.ErrorOccurred += PushChannel_ErrorOccurred;
        pushChannel.ShellToastNotificationReceived += PushChannel_ShellToastNotificationReceived;
        pushChannel.HttpNotificationReceived += PushChannel_HttpNotificationReceived;
        System.Diagnostics.Debug.WriteLine(pushChannel.ChannelUri.ToString());
    }
}
```

You can use three types of notifications. The first and simplest is the toast notification. With a toast notification you can pass a title, a string of content, and a parameter. The title will be boldfaced when displayed, the content will follow nonboldfaced, and the parameter will not be shown, but it is what is sent to your application when the user taps on the toast message. This can contain
