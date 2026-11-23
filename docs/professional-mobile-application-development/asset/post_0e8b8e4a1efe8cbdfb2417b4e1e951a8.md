
```java
topToolBar.add(btnVixens);
topToolBar.add(btnLeagues);
add(topToolBar);
}
```

## Getting the Vixens Roster

When the app is first loaded, call is made out to the Derby web service to obtain the roster for the Lansing Derby Vixens and then binds the data to the SimpleList UI control. The service returns the data in JSON format, exactly the same as the previous examples on other platforms.

## Getting the Roster

The following code goes out to the web service, obtains the raw data in JSON format, and then converts into an array of DerbyName objects:

```java
private DerbyName[] getDerbyNames(String teamName) {
    DerbyName[] tmpRtn = null;
    teamName = replaceAll(teamName, " *", "%20");
    String requestURL = "http://derbynames.gravityworksdesign.com/
    DerbyNamesService.svc/DerbyNames?$filter=LeagueId%20eq%20' " +
    teamName + "'";
    String response = NetworkHelper.getDataFromStream(requestURL);
    try {
        JSONObject json = new JSONObject(response);
        JSONArray jsonArray = json.getJSONArray("d");
        int total = jsonArray.length();
        tmpRtn = new DerbyName[total];
        for (int i = 0; i < total; i++) {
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

```java
JSONObject json = new JSONObject(response);
JSONArray jsonArray = json.getJSONArray("d");

int total = jsonArray.length();
tmpRtn = new DerbyName[total];

for (int i = 0; i < total; i++) {
    String derbyGirlJSON = jsonArray.getString(i);

    tmpRtn[i] = new DerbyName();
    tmpRtn[i].fromJSON(derbyGirlJSON);
}
```

fromJSON is a custom created method found in the DerbyName class. This function contains the logic that takes the raw JSON item and maps it to your DerbyName object:

```java
public void fromJSON(String jsonString) {
    try {
        JSONObject json = new JSONObject(jsonString);

        // build the derby name object from JSON
        derbyNameId = json.getInt("DerbyNameId");
        setName(json.getString("Name"));
        setNumber(json.getString("Number"));
        setLeague(json.getString("League"));
    } catch (JSONException ex) {
        ex.printStackTrace();
    }
}
```

Once the data from the web service has been converted from JSON into an array of DerbyName objects, you loop each object and add it to the simple list, which is named lstDerbyData:

```java
private void bindTeamDataOnScreen(String teamName) {
    clearListItems();
    DerbyName[] derbyData = getDerbyNames(teamName);

    for (int i = 0; i < derbyData.length; i++) {
        lstDerbyData.add(derbyData[i].getName());
    }
}
```

## Team Names

Team names are loaded in the simple list when the TeamNames button has focus in the toolbar. The team names are loaded very similarly as the Vixens were loaded, but you make a call to a different web service to obtain the team names:

```java
private String[] getDerbyLeagues() {
    String[] tmpRtn = null;
    String requestURL = "http://derbynames.gravityworksdesign.com/
    DerbyNamesService.svc/Leagues";
    String response = NetworkHelper.getDataFromStream(requestURL);
    try {
        JSONObject json = new JSONObject(response);
        JSONArray jsonArray = json.getJSONArray("d");

        int total = jsonArray.length();
        tmpRtn = new String[total];

        for (int i = 0; i < total; i++) {
            JSONObject league = jsonArray.getJSONObject(i);
            tmpRtn[i] = league.getString("LeagueName");
        }
    } catch (JSONException e) {
        //TODO: handle error
    }

    // return
    return tmpRtn;
}
```

When the team names are loaded in the simple list, you also set a command that will be fired when the item in the simple list is touched. This adds the functionality that enables you to see the roster for the team when it is selected.

```java
private void bindLeagueDataOnScreen() {
    clearListItems();
    String[] leagueData = getDerbyLeagues();

    for (int i = 0; i < leagueData.length; i++) {
        lstDerbyData.add(leagueData[i]);
    }

    lstDerbyData.setCommand(new CommandHandler() {
        public void execute(ReadOnlyCommandMetadata metadata, Object context) {
            if (context instanceof SimpleList) {
                String teamName = ((SimpleList)context).get(lstDerbyData.getFocusRow()).toString();
                bindTeamDataOnScreen(teamName);
            }
        }
    }, new ReadOnlyCommandMetadata(
        CommandMetadata.COMMAND_ID), lstDerbyData);
}
```

## BlackBerry Eclipse Specifics

If you are used to the Eclipse environment, you will be right at home using this method of creating BlackBerry apps. Debugging and writing code is the same as the other platforms that use Eclipse.

## Installing Signing Keys

You can install the BlackBerry signing keys in the Eclipse BlackBerry JDE plug-in by accessing the Signature Tool under the BlackBerry Java Plug-in preferences as shown in Figure 9-14.

Selecting install starts the wizard where you will select each .csi file that you were e-mailed from RIM. After you have installed each of the .csi files, you will be ready to sign your applications as they are built.

It's also important to note that in order to sign your application, the signing tool needs to communicate with RIM over the Internet, and RIM is not shy about sending e-mails when this process happens.

![](img/a2ee65fa12dec630c30eee1873b57f84_299_0.png)

FIGURE 9-14: BlackBerry JDE plug-in Signature tool

## BlackBerry Development with WebWorks

WebWorks is another BlackBerry app development approach that enables developers to create BlackBerry apps using standard web technologies, such as CSS, HTML, and JavaScript. You can use whatever IDE that supports HTML/CSS that you are comfortable working with. These WebWorks apps are standalone BlackBerry apps, which means they are not the mobile websites that we talked about in Chapter 5. WebWorks apps are installed locally to the BlackBerry device and do not need to run the HTML on a web server. These apps are packaged into a container that can be viewed by a “headless” browser engine on the BlackBerry device that renders the HTML/CSS for the app.

Depending on the type of app you are creating, this may be a great solution to rapidly develop a BlackBerry app using technologies you are already familiar with. Because WebWorks apps are HTML, existing libraries such as jQuery, Sencha, or other popular JavaScript tools can be imported into your app. WebWorks apps can also take advantage of BlackBerry-specific features and provide the native experience BlackBerry users are accustomed to.

## WebWorks SDK

The BlackBerry WebWorks SDK is a set of command-line tools that are used to compile, sign, and package WebWorks projects. The Java SE SDK is a prerequisite, so make sure it is installed before you try to install the WebWorks SDK. You can find the WebWorks SDK at http://bdsc.webapps.blackberry.com/html5/download/adk.

## Anatomy of a BlackBerry WebWorks Project

Because WebWorks projects are created with HTML, you can use your favorite IDE to create and maintain them. For the examples, you will be using Visual Studio. Figure 9-15 shows a newly created WebWorks project.

![](img/a2ee65fa12dec630c30eee1873b57f84_299_1.png)

FIGURE 9-15: BlackBerry WebWorks app

BlackBerry WebWorks apps have a very simple project structure consisting of a few files. This allows you to follow whatever HTML/CSS conventions you may have in place for images and asset files.

- config.xml: The WebWorks configuration XML file is where settings specific to the app are stored. Settings such as the name, application permissions, and start page are defined in this file.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<widget xmlns="http://www.w3.org/ns/widgets"
        xmlns:rim="http://www.blackberry.com/ns/widgets"
        version="1.0.0.0" rim:header="WebWorks Sample">
    <name>Hello World</name>
    <description>This is a sample application.</description>
    <content src="index.html"/>
</widget>
```

- index.html: This is the first screen of your app when it loads.

```html
<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    <meta name="viewport" content="width=device-width, height=device-height, user-scalable=no, initial-scale=1.0">
    <title>Hello BlackBerry</title>
</head>
<body>
    <p>Hello BlackBerry</p>
</body>
</html>
```

The anatomy of a WebWorks project is simple, and we suggest that you follow a common web directory structure strategy when developing your WebWorks app. This structure may look similar to the structure shown in Figure 9-16.

![](img/a2ee65fa12dec630c30eee1873b57f84_300_0.png)

FIGURE 9-16: Common web directory structure

## Ripple

Ripple is a mobile environment emulator in a web browser. Ripple enables you to test your BlackBerry WebWorks apps without all the hassle that comes with the BlackBerry simulators. Although Ripple was recently purchased by RIM, Ripple is not just for use with BlackBerry WebWorks projects; it works great for testing PhoneGap (see Chapter 11) projects as well.

Since RIM purchased the Ripple emulator, it has been promoting its use with WebWorks development. Ripple's tools include:

- Platform switching
- Capability to simulate accelerometer actions
- Capability to modify location information
