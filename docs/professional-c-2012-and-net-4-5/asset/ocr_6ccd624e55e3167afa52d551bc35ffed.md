```
<Wins>41</Wins>
</Racer>
<Racer>
<FirstName>Nigel</FirstName>
<LastName>Mansell</LastName>
<Country>England</Country>
<Starts>187</Starts>
<Wins>31</Wins>
</Racer>
// ... more sample data
```

For verifying the results that should be returned, verification data is created that matches the request with the sample data with the Formula1VerificationData method:

```
internal static XElement Formula1VerificationData()
{
    return XElement.Parse(@"
<Racers>
<Racer Name="Mika Hakkinen" Country="Finland" Wins="20" />
<Racer Name="Kimi Raikkonen" Country="Finland" Wins="18" />
</Racers>");
}
```

The loader of the test data implements the same interface—IChampionsLoader—as the ChampionsLoader class. This loader just makes use of the sample data; it doesn't access the web server:

```
public class F1TestLoader : IChampionsLoader
{
    public XElement LoadChampions()
    {
        return XElement.Parse(Formula1SampleData());
    }
}
```

Now it's easy to create a unit test that makes use of the sample data:

```
[TestMethod]
public void TestChampionsByCountry2()
{
    Formula1 f1 = new Formula1(new F1TestLoader());
    XElement actual = f1.ChampionsByCountry2("Finland");
    Assert.AreEqual(Formula1VerificationData().ToString(),
        actual.ToString());
}
```

Of course, a real test should not only cover a case that passes Finland as a string and two champions are returned with the test data. Other tests should be written to pass a string with no matching result, a case in which more than two champions are returned, and probably a case in which the number sort order would be different from the alphanumeric sort order.

# Fakes Framework

It's not always possible to refactor the method that should be tested to be independent of a data source. This is when the Fakes Framework becomes very useful. This framework is part of Visual Studio Ultimate Edition.