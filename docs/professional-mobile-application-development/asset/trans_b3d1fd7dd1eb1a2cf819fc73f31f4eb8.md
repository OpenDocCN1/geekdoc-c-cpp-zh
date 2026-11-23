

## 离线存储

Offline storage refers to any data that you will persist on the device. It can be as simple as a property bag, storing key-value pairs, or updating resource files, or it can be as complex as a full SQLite database.

### SQLite

Titanium provides the developer with an interface to store data. This is exposed through the Titanium.Database namespace. You can create a database programmatically, but I would recommend installing one from a SQLite script in your resources folder:

```
var db = Ti.Database.install('../derbygirls.sqlite','derbygirls');
```

Once the database is on the device, make standard CRUD calls using the SQLite syntax:

```
var teamName = 'Lansing Derby Vixens';
var rows = db.execute('SELECT * FROM DerbyNames WHERE TeamName=' + teamName + '');
var data = [];
(title: '' + rows.fieldByName('Name') + ' - ' + rows.fieldByName('JerseyNumber') + '');
var derbyNameTable = Ti.UI.createTableView({
    data:data
});
var currentWindow = Ti.UI.currentWindow;
currentWindow.add(derbyNameTable);
```

If you do not need to store relational data sets, but still want to store large pieces of information or content, the option afforded to you is Isolated Storage.

### Isolated Storage

In most mobile SDKs you are allowed a sandboxed area of the filesystem most commonly known as isolated storage. Titanium exposes this functionality through its Titanium.Filesystem namespace.

Reasons to use isolated storage would be to store resources downloaded remotely or saving large data sets outside of a database environment. The following code looks on the filesystem and if it finds it adds it to the specified window.

```
for (var i = 0; i < derbyTeams.length; i++)
{
    var teamLogo = Titanium.Filesystem.getFile(derbyTeams[i].TeamId + '.jpg');
    if (!teamLogo.exists())
    {
        Ti.API.error("We have not loaded a logo for this team yet.");
        return;
    }
    else{
        var logoItem = Ti.UI.createImageView({
            image: teamLogo,
            height: auto,
            width: auto
        });
        win1.add(logoItem);
    }
}
```

## Preferences and Settings

Using the Property Bag (Preferences and Settings) is the simplest form of offline storage available. It is mostly used for storing authentication tokens and default display parameters. With the Titanium.App.Properties namespace, you can persist these properties between application runs. The following code shows how to save and retrieve properties from the property bag.

```
//Setting the UserName
Ti.App.Properties.setString("username", "derbyfan419");
//Getting the Hashed Password from Property Bag
var hashedPassword = Ti.App.Properties.getString("password");
```

Storing lots of information on your device can be time-consuming and difficult to maintain, so often applications query data from a remote device. Web services provide an easy way to retrieve these sets of data.

## Web Service

This section shows examples to query from the web service created in Chapter 3, discusses formatting the data to be read by Titanium, and describes some of the "gotchas" that occur in platform-specific calls to a web service.

## JSON Is Your Friend

Chapter 3 discussed the technology used to create the web service, but — platforms aside — what you really need to wrap your head around is JavaScript Object Notation (JSON). JSON is a simplified way to store your data in a serialized way over the wire, while still following the structure of the initial object. The service you use outputs JSON to parse in the app. A great resource to see how a JSON object is outlined is the Json Parser Online (http://json.parser.online.fr/), as shown in Figure 10-14.

![](img/a2ee65fa12dec630c30eee1873b57f84_332_0.png)

The JSON parser gives you a nice visualization of the object, and shows any parsing errors. Effectively an array of dictionaries (key-value pairs), a JSON object can provide you with an entire object graph with little overhead.

Something to note at this point: when building up URLs to send in an XHR request in Titanium for Android (at least as of Titanium version 1.7), you have to do some postprocessing to it before passing it to be sent. If you are building for iPhone, you don't have to worry. The following code shows the call necessary to format these request strings for Android.

```
if (Titanium.Platform.name == 'android') {
    requestString = requestString.replace(/\s/g, '%20');
}
```

What follows is the odata object that holds the getData function. When retrieving data from the service, pass the parameters to it, parse the response as JSON, and then pass it to the successFunction callback to bind the data to the window:

```
function odata() {
    this.getData = function (requestString, successFunction) {
        if (Titanium.Platform.name == 'android') {
            requestString = requestString.replace(/\s/g, '%20');
        }
        var xhr = Titanium.Network.createHTTPClient();
        xhr.onload = function () {
            var response = JSON.parse(this.responseText);
            var result = response.d.results;

            // for some reason oData will return it both ways, in .d and .d.results
            if (result == null) {
                result = response.d;
            }

            var gotData = new Date();
            successFunction(result);
        });

        xhr.onerror = function (e) {
            Titanium.UI.createAlertDialog({title: 'Error retrieving data', message:
            'An error occurred retrieving data. Please try later.'}).show();
            Titanium.API.error(requestString);
        });

        xhr.open('GET', requestString);
        xhr.setRequestHeader('Accept', 'application/json');
        var send = new Date();
        xhr.send();
    };
}
```

This class is included in app.js so that all other windows can call into it statically if necessary:

```
Titanium.include('network/odata.js');
var odata = new odata();
```

Next is the derbyservice class, which is also included in app.js:

```
Titanium.include('network/derbyservice.js');
var derbyservice = new derbyservice();
```

It provides the method calls in the views to get data to bind:

```
function derbyservice(){
    var baseServiceUrl =
    'http://derbynames.gravityworksdesign.com/DerbyNamesService.svc/*';
    this.getAllNames = function (successFunction)
    {
        var serviceString = baseServiceUrl + '*DerbyNames';
        odata.getData(serviceString, successFunction);
    }
    this.getTeamNames = function(successFunction)
    {
        var serviceString = baseServiceUrl + 'Leagues';
        odata.getData(serviceString, successFunction);
    }
    this.getRoster = function (successFunction, leagueName)
    {
        var serviceString = baseServiceUrl +
        "DerbyNames?filter=League eq '" + leagueName + "'";
        odata.getData(serviceString, successFunction);
    }
}
```

Now that you have a way to get data, this section discusses using location to pare down or request data.

## GPS

As more and more people get smartphones with built-in GPS devices, the call for location-based content, information, games, social media integration, and driving directions is expected. Titanium does provide access to the metal for talking with the GPS. The methods to access GPS are available in the Titanium.Geolocation namespace within Titanium Mobile.

Depending on your usage, the geolocation API allows you to set the accuracy of the GPS data returned. You are afforded multiple options: Best, Nearest Ten Meters, Hundred Meters, Kilometer, and Three Kilometers. It is best practice to set your accuracy to one of these options prior to accessing the GPS:

```
Titanium.Geolocation.accuracy = Titanium.Geolocation.ACCURACY_BEST;
```

The GPS also has an understanding of how far the device has moved, and triggers an update event when the threshold of the distance filter has been crossed. Distance Filter is a double, and it is in meters. Default, if nothing, is set to 0, which means GPS update events are continuously fired.

```
Titanium.Geolocation.distanceFilter = 15.24; //50 Feet
```

To get the position as reported by the GPS, you must call the Geolocation function getCurrentPosition. It provides object location with the following properties: latitude, longitude, altitude, accuracy, altitudeAccuracy, heading, speed, and timestamp. The location property contains the following subproperties: magneticHeading, trueHeading, accuracy, x, y, z, and timestamp. The following code shows how to query the current position of the device and check with the web service to see what teams are close to your location:

```
var cityToQueryBy = 'Lansing';
Titanium.Geolocation.getCurrentPosition(function(e)
{
var latitude = e.coords.latitude;
var longitude = e.coords.longitude;
var altitude = e.coords.altitude;
var accuracy = e.coords.accuracy;
var altitudeAccuracy = e.coords.altitudeAccuracy;
var heading = e.coords.heading;
var speed = e.coords.speed;
var timestamp = e.coords.timestamp;
//This turns your location into a human readable object
Titanium.Geolocation.reverseGeocoder(latitude, longitude, geolocationCallback);
```

