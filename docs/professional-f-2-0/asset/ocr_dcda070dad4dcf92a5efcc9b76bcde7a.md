```
let getYahooWeather id =
    sprintf "http://weather.yahooapis.com/forecastsrs?w=%d" id |>
    XDocument.Load
```

To add the information, we need to create an XElement that represents information about a community:

```
let makeCommunityInfoElement (s:string) =
    new XElement(XName.Get("communityInfo"),s)
```

One notable thing about this statement is that if s is not constrained to string, the XElement constructor will not determine which constructor overload to call. This is because there are two constructors that have an XName as a first parameter combined with a second parameter.

When we have these tools, all that is needed is a function that will insert an XElement in some location in the document that makes sense. If what is wanted is an element to be inserted after all the individual forecast elements, write the following:

![](bbox=[0.09, 0.38, 0.15, 0.45])

```
let insertCommunityInfo (doc:XDocument) (commInfo:XElement) =
    let last sequence =
        Seq.skip (sequence |> Seq.length - 1 )
        Seq.head
    let lastForecast =
        doc.Descendants()
        |> Seq.filter (fun(e) -> e.Name.LocalName = "forecast*")
        |> last
    do commInfo |> lastForecast.AddAfterSelf
```

Code snippet XmIDemo.fs

One thing that is quickly found is that there is no last method on seq<'a>, so one will need to be written. Doing so is a matter of skipping to the next to last item using Seq.skip, passing it a length based on Seq.length - 1, and then taking the Seq.head of the resulting one item sequence.

When a workable implementation of last is written, we can much more easily get the last forecast by taking all elements via document.Descendants(), filtering by forecast, and taking the last item using last.

With lastForecast, the next step is to take the communityInfo XElement and pass it to the AddAfterSelf method. In this case, the do syntax is used to more clearly specify that what follows will cause a side effect. Although we could achieve the same result by passing the result of AddAfterSelf to ignore, using the do syntax more explicitly signals the reader of the code that we are doing something that causes a side effect, namely, mutating the XML structure by adding an element.

Next, put this all together using the following:

```
let townDoc = 2484280 |> getYahooWeather
let townInfo =
    "Fine Bedroom Community with Two Sushi Bars" |>
    makeCommunityInfoElement
do insertCommunityInfo townDoc townInfo
```