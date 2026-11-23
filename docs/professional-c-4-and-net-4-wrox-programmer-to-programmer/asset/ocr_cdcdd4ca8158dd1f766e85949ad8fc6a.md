```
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
new XElement("b", String.Format("{0}", (1)*,
race.Country),
race.Date.ToShortDateString()),
new XElement("b", String.Format("{0}",
race.Winner)).ToString()
)};
});
// Return ATOM or RSS based on query string
```