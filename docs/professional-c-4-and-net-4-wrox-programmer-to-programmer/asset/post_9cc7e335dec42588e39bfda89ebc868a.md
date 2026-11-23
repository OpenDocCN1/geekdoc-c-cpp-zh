
![](img/70ec1e507fa16a933b9a183760a019c9_1450_0.png)

To use the Syndication API, the assembly System.ServiceModel is referenced with the application. The OnGetFeed() event handler method is set to the Click event of the button showing the Get Feed text. The code needed to read the application is really simple. First, the XML content from the RSS feed is read into the XmlReader class from the System.Xml namespace. Rss20FeedFormatter accepts an XmlReader with the ReadFrom() method. For data binding, the Feed property that returns a SyndicationFeed is assigned to the DataContext of the Window, and the Feed.Items property that returns IEnumerable<SyndicationItem> is assigned to the DataContext of a DockPanel container:

```
private void OnGetFeed(object sender, RoutedEventArgs e)
{
    try
    {
        using (var reader = XmlReader.Create(textUrl.Text))
        {
            var formatter = new Rss20FeedFormatter();
            formatter.ReadFrom(reader);
            this.DataContext = formatter.Feed;
            this.feedContent.DataContext = formatter.Feed.Items;
        }
    }
    catch (WebException ex)
    {
        MessageBox.Show(ex.Message, "* Syndication Reader*");
    }
}
```

The XAML code that defines the user interface is shown next. The Title property of the Window class is bound to the Title.Text property of the SyndicationFeed to display the title of the feed.

In the XAML code, a DockPanel named heading, which contains a Label bound to Title.Text and a Label bound to Description.Text, is defined. Because these labels are contained within the DockPanel named feedContent, and feedContent is bound to the Feed.Items property, these labels give title and description information about the current selected item.

A list of items is displayed in a ListBox that uses an ItemTemplate to bind a label to the Title.

The DockPanel named content contains a Frame element that binds the Source property to the first link of an item. With that setting, the Frame control uses the web browser control to display the content from the link:

```
<Window x:Class="Wrox.ProCSharp.Syndication.SyndicationReaderWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="{Binding Path=Title.Text}" Height="300" Width="450">
<DockPanel x:Name="feedContent">
    <Grid DockPanel.Dock="Top">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="50" />
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="90" />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
    </Grid.RowDefinitions>
    <Label Grid.Column="0" Margin="5,-5,-5,15">
        <TextBlock Grid.Column="0" Margin="5" x:Name="txtLink" MinWidth="150">
            http://blogs.thinktecture.com/cagel/rss.aspx
        </TextBlock>
    </Label>
    <Button Grid.Column="2" Margin="5" MinWidth="80"
        Click="OnGetFeed">Get Feed</Button>
    </Grid>
    <StackPanel Orientation="Vertical" Background="LightGreen"
        DockPanel.Dock="Top" x:Name="heading">
        <DockPanel DockPanel.Dock="Top" Content="{Binding Path=Title.Text}">
            <Label DockPanel.Dock="Top" Content="{Binding Path=Title.Text}"/>
            <Label FontSize="18" />
        </DockPanel>
        <StackPanel DockPanel.Dock="Top" Content="{Binding Path=Description.Text}" />
    </StackPanel>
    <ListBox DockPanel.Dock="Left" ItemsSource="{Binding}"
        Style="{StaticResource listBoxStyle}">
        <ListBox.ItemTemplate>
            <DataTemplate>
                <StackPanel Orientation="Vertical">
                    <TextBlock Text="{Binding Path=Title.Text}" />
                    <HorizontalContentAlignment Stretch="Stretch" />
                </StackPanel>
            </DataTemplate>
        </ListBox.ItemTemplate>
    </ListBox>
    <DockPanel x:Name="content">
        <Label DockPanel.Dock="Top" Content="{Binding Path=Description.Text}" />
        <Frame Name="Sources" Source="{Binding Path=Links[0].Uri}" />
    </DockPanel>
</DockPanel>
</Window>
```

code snippet SyndicationReader/SyndicationReader.xaml

## OFFERING SYNDICATION FEEDS SAMPLE

Reading syndication feeds is one scenario in which the Syndication API can be used. Another is to offer a syndication feed to RSS and Atom clients.

For this, Visual Studio 2010 offers the Syndication Service Library template, which you can use to start with. This template defines a reference to the System.ServiceModel library, and adds an application configuration file to define a WCF endpoint.

To offer data for the syndication feed, the ADO.NET Entity Framework is helpful. In the sample application, the Formula-1 database is used, which you can download from the Wrox web site at www.wrox.com with the sample applications for the book. The ADO.NET Entity Data Model item with the name FormulaModel.edmx is added to the project. Here, the tables Racers, RaceResults, Races, and Circuits are mapped to entity classes Racer, RaceResult, Race, and Circuit, as shown in Figure 47-3.

![](img/70ec1e507fa16a933b9a183760a019c9_1451_0.png)

FIGURE 47-3

Check out Chapter 31, "ADO.NET Entity Framework," for more information.

The project template creates a file IService1.cs that contains the contract of the WCF service. The interface contains the CreateFeed() method, which returns a SyndicationFeedFormatter. Because SyndicationFeedFormatter is an abstract class, and the real types are either Atom10FeedFormatter or Rss20FeedFormatter, these types are listed with the ServiceKnownTypeAttribute, so the type is known for serialization.

The attribute WebGet defines that the operation can be called from a simple HTTP GET request that can be used to request syndication feeds. WebMessageBodyStyle.Bare defines that the result type (the XML from the syndication feed) is sent as it is without adding an XML wrapper element around it:

```
using System.ServiceModel;
using System.ServiceModel.Syndication;
using System.ServiceModel.Web;

namespace Wrox.ProCSharp.Syndication
{
    [ServiceContract]
    [ServiceKnownType(typeof(Atom10FeedFormatter))]
    [ServiceKnownType(typeof(Rss20FeedFormatter))]
    public interface IFormula1Feed
    {
        [OperationContract]
        [WebGet(UriTemplate = "*", BodyStyle = WebMessageBodyStyle.Bare)]
        SyndicationFeedFormatter CreateFeed();
    }
}
```

code snippet SyndicationService/IFormula1Feed.cs

The implementation of the service is done in the class Formula1Feed. Here, a SyndicationFeedItem is created, and various properties of this class such as Generator, Language, Title, Categories, and Authors are assigned. The Items property is filled from a LINQ query that requests the winners of Formula-1 races of the requested date. The select clause of this query creates a new anonymous type that is filled with a few properties which then is used by a Select() method to create a SyndicationItem for every winner. With SyndicationItem, the Title property is assigned to plain text containing the country of the race. The Content property is filled with the help of LINQ to XML. XElement classes are used to create HTML code that is interpreted by the browser. This content shows the date of the race, the country, and the name of the winner.

Depending on the query string to request the syndication, the SyndicationFeed is formatted with the Atom10FeedFormatter or the Rss20FeedFormatter:

```
using System;
using System.ServiceModel.Syndication;
using System.ServiceModel.Web;
using System.Xml.Linq;

namespace Wrox.ProCSharp.Syndication
{
    public class Formula1Feed: IFormula1Feed
    {
        public SyndicationFeedFormatter CreateFeed()
        {
            DateTime fromDate = DateTime.Today - TimeSpan.FromDays(365);
            DateTime toDate = DateTime.Today;
string from = WebOperationContext.Current.IncomingRequest.UriTemplateMatch
.QueryParameters["from"];
string to = WebOperationContext.Current.IncomingRequest.UriTemplateMatch
.QueryParameters["to"];
if (from == null && to == null)
{
try
{
fromDate = DateTime.Parse(from);
toDate = DateTime.Parse(to);
}
catch (FormatException)
{
// keep the default dates
}
}
// Create a new Syndication Feed.
var feed = new SyndicationFeed();
feed.Generator = "Pro C# 4.0 Sample Feed Generator";
feed.BaseAddress = new Uri("http://www.example.com/");
feed.LastUpdatedTime = new DateTimeOffset(DateTime.Now);
feed.Title = SyndicationContent.CreatePlaintextContent(
"Formula results");
feed.Categories.Add(new SyndicationCategory("Formula1"));
feed.Authors.Add(new SyndicationPerson("webchristiannagel.com",
"Christian Nagel", "http://www.christiannagel.com"));
feed.Description = SyndicationContent.CreatePlaintextContent(
"Sample Formula 1");
using (var data = new RaceEntities())
{
var races = (from racer in data.Racers
from raceResult in racer.RaceResults
where raceResult.Race.Date > fromDate &&
raceResult.Race.Date < toDate &&
raceResult.Position == 1
orderby raceResult.Race.Date
select new
{
Country = raceResult.Race.Circuit.Country,
Date = raceResult.Race.Date,
Winner = racer.Firstname + " " + racer.Lastname
}).ToArray();
}
feed.Items = races.Select(race =>
{
return new SyndicationItem
{
Title = SyndicationContent.CreatePlaintextContent(
string.Format("{0} GP", race.Country)),
Content = SyndicationContent.CreateXHtmlContent(
new XElement("p",
new XElement("b", String.Format("{0}", race.Country),
race.Date.ToShortDateString()),
new XElement("b", String.Format("{0}",
race.Winner)).ToString()
)};
});
// Return ATOM or RSS based on query string
```
