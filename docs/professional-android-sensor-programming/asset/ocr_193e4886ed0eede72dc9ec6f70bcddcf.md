After the code is executed, the response from the web service is located in the variable name response. A typical response from the GeoNames web service is presented in Listing 9-8.

# LISTING 9-8: GeoNames METAR web service response

```
{
    "weatherObservation": {
        "weatherCondition": "n/a",
        "clouds": "n/a",
        "observation": "KNQI 021756Z 30004KT 10SM CLR 13/07 A3017 RMK AO2 SLP218",
        "windDirection": 300,
        "ICAO": "KNQI",
        "elevation": 12,
        "seaLevelPressure": 1021.8,
        "countryCode": "US",
        "lng": "-122.03333333333333",
        "dewPoint": "-7.2",
        "temperature": "12.8",
        "windSpeed": "04",
        "hectoPascal": 68,
        "datetime": "2012-02-02 17:56:00",
        "stationName": "Mountain View, Moffett Field",
        "lat": 37.416666666666664
    }
}
```

The response from the web service contains more than just a METAR string. In fact, it contains the decoded sea-level pressure in the field name seaLevelPressure. Though this field does represent the sea-level pressure, this chapter focuses on how to decode the METAR string. Knowing how to decode the SLP part of a METAR string will allow an app to make use of many different weather data sources that may not return the decoded sea-level pressure.

The weather METAR string is located in the "observation" field of the JSON web service response. After receiving the response, the MetarAsyncTask.doInBackground() method uses the JSON library in Android to parse the METAR string and locate the sea-level pressure data. It does this in the following code:

```
JSONObject json = new JSONObject(response);

String observation = json
    .getJSONObject("weatherObservation")
    .getString("observation");

// Split on whitespace
String[] values = observation.split("\\s+");

// Iterate of METAR string until SLP string is found
String slipString = null;
for (int i = 1; i < values.length; i++)
{

```