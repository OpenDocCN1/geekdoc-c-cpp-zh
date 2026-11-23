```
topToolBar.add(btnVixens);
topToolBar.add(btnLeagues);
add(topToolBar);
}
```

# Getting the Vixens Roster

When the app is first loaded, call is made out to the Derby web service to obtain the roster for the Lansing Derby Vixens and then binds the data to the SimpleList UI control. The service returns the data in JSON format, exactly the same as the previous examples on other platforms.

# Getting the Roster

The following code goes out to the web service, obtains the raw data in JSON format, and then converts into an array of DerbyName objects:

```
private DerbyName[] getDerbyNames(String teamName) {
DerbyName[] tmpRtn = null;
teamName = replaceAll(teamName, " *", "*20");
String requestURL = "*http://derbynames.gravityworksgdesign.com/
DerbyNamesService.avc/DerbyNames?$filter=LeagueId%20eq%20* " +
teamName + "*'";
String response = NetworkHelper.getDataFromStream(requestURL);
try {
JSONObject json = new JSONObject(response);
JSONArray jsonArray = json.getJSONArray("d");
int total = jsonArray.length();
tmpRtn = new DerbyName[total];
for (int i=0;i<total;i++) {
String derbyGirlJSON = jsonArray.getString(i);
tmpRtn[i] = new DerbyName();
tmpRtn[i].fromJSON(derbyGirlJSON);
}
} catch (JSONException e) {
//TODO: handle error
}
// return
return tmpRtn;
}
```

Recent versions of the BlackBerry SDK include libraries that assist in the parsing of JSON, which makes this task quite simple. In your code you load the raw JSON text into a new JSONObject and then loop through items in the created array, calling a function created on your DerbyName class that will map the raw JSON to the DerbyName object: