```
</StackPanel>
</DataTemplate>
</ListBox.ItemTemplate>
</ListBox>
</controls:PanoramaItem>
```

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

![](bbox=[0.68, 0.34, 0.88, 0.6])

FIGURE 8-18: Binding to leagues

# DISTRIBUTION

To distribute applications in the App Hub you must create a developer account at https://users.create.msdn.com/Register. Registration costs $99 per year and allows you to:

+   - Make free, paid, or ad-funded apps and games.
+   - Submit unlimited paid apps to Windows Phone Marketplace.
+   - Submit up to 100 free apps to Windows Phone Marketplace; additional submissions are $19.99 USD per submission.
+   - Expand your reach with worldwide distribution and trial options.

Additionally, all apps are content and code-certified.

Figure 8-19 shows the site for creating a Microsoft Developer account. Note that the Student account type has specific requirements.

Microsoft DreamSpark (http://www.dreamspark.com/Product/Product.aspx?productid=26) is a program for students, and gives them a free App Hub account.

Submitting your application to the App Hub is a five-step process. First, you upload your compiled application XAP file. The XAP file is the binary for your application that will be pushed to the phone. To do this you must have a unique name for your application, you must select whether this application is being released to the public or simply being distributed to the App Hub for a private beta test, and you need to specify a version for your app. Next, you must provide an application description (this includes category of app, keywords, detailed description, languages supported, and art assets). Third, you set up your price and select what markets you want to distribute your application in. Next, you provide test information so that the developer in charge of approving your app understands the use cases.