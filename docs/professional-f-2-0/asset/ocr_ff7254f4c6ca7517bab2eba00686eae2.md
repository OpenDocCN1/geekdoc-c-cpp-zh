```
private string RecommendedAttireField;
private string WeatherField;
```

```
public System.Runtime.Serialization.ExtensionDataObject ExtensionData
{
    get
    {
        return this.extensionDataField;
    }
    set
    {
        this.extensionDataField = value;
    }
}
```

```
[System.Runtime.Serialization.DataMemberAttribute()]
public double AverageExpectedTemperature
{
    get
    {
        return this.AverageExpectedTemperatureField;
    }
    set
    {
        this.AverageExpectedTemperatureField = value;
    }
}
```

```
[System.Runtime.Serialization.DataMemberAttribute()]
public string City
{
    get
    {
        return this.CityField;
    }
    set
    {
        this.CityField = value;
    }
}
```

```
[System.Runtime.Serialization.DataMemberAttribute()]
public string RecommendedAttire
{
    get
    {
        return this.RecommendedAttireField;
    }
    set
    {
        this.RecommendedAttireField = value;
    }
}
```