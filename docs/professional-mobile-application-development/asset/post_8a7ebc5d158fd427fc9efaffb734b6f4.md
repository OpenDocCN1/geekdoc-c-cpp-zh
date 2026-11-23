
- Capability to trigger phone calls
- Web Inspector tools

Ripple provides an environment that developers as well as designers will be comfortable with. The app is shown in the middle of the screen, within a mobile phone skin, and the emulator settings are listed along the right and left sides of the phone as shown in Figure 9-17.

The address bar on top of the Ripple emulator enables developers/designers to navigate to the exact screen they wish to work with.

![](img/a2ee65fa12dec630c30eee1873b57f84_301_0.png)

### FIGURE 9-17: Ripple testing environment

Because Ripple is a web browser, the first option is to host the HTML files on a server someplace and access them. In most situations that would be cumbersome, and it makes more sense to keep your files local.

To access your mobile app in Ripple from the local filesystem, copy the contents into the RippleSites directory:

- Windows XP: C:\Documents and Settings\<Username>\RippleSites
- Windows 7: C:\Users\<Username>\RippleSites
- Mac OS: /Users/<Username>/RippleSites

After the project has been copied to the RippleSites directory, you can enter `http://localhost:9900/<SiteName>`. For example, `http://localhost:9900/Derby/index.html`.

## Implementing the Derby App with WebWorks

The requirements with the WebWorks version is to list the roster from the Lansing Derby Vixens roller derby team as the primary function, then list all of the roller derby teams in the world with the ability to see their team rosters.

## User Interface

The user interface is created with HTML, making it very easy to change as the app is being created. The Derby app has a toolbar on the top of the screen, and then a list of data as shown in Figure 9-18.

The toolbar in this implementation is simply two HTML anchor tabs within a div. The only thing to note is a CSS class applied to the `lnkRoster` anchor. This enables you to apply styling that indicates in the toolbar which roster you are working with.

For the list of data, just create an unordered list that will eventually get populated with the information you want to display:

```
<body id="mainbody">
<div id="header">
    <a id="lnkRoster" class="selected" href="roster.html">Roster</a>
    <a id="lnkLeagues" href="index.html">Team Names</a>
</div>
<div id="RosterList">
    <ul></ul>
</div>
</body>
```

![](img/a2ee65fa12dec630c30eee1873b57f84_302_0.png)

FIGURE 9-18: WebWorks Derby app

## Getting the Roster

The first screen that appears when the app starts up is a list of the Lansing Derby Vixens. You use the `Roster.html` file to list not only the Derby Vixens, but players from other teams as well. It's important to note that all of the logic that is being added is JavaScript and is not WebWorks-specific.

The first thing you do is see if the league name was passed as a query string value. Using the following code, the LeagueName would be 'Test League' if the roster HTML was accessed the following way `/roster.html?LeagueName='Test League':

```
var leagueName = getParameterByName('LeagueName');
```

The getParameterByName function uses some regular expression magic to filter out and return the requested parameter:

```javascript
function getParameterByName(name) {
    var name = name.replace(/\[/g, '\\[').replace(/\]/g, '\\]');
    var regexS = "[\\?&]" + name + "=([^&#]*)";
    var regex = new RegExp(regexS);
    var results = regex.exec(window.location.href);
    if (results == null)
        return "";
    else
        return decodeURIComponent(results[1].replace(/\+/g, " "));
}
```

If a parameter was not passed in, you default to requesting the Lansing Derby Vixen data and bind it to your unordered list:

```html
<script type="text/javascript">

    var leagueName = getParameterByName('LeagueName');
    if (leagueName == "") {
        leagueName = "Lansing Derby Vixens";
        jQuery("#lnkRoster").text(leagueName);
    }

    appendRosterDataOnScreen(getDerbyNames(leagueName),
        "RosterList", true);

</script>
```

In the example, two functions are required to get the roster information from the web service. The getDerbyNames function takes in the name of the team for which you want to receive the roster, and builds the URL to the web service:

```javascript
function getDerbyNames(teamName) {
    teamName = teamName.replace(/ /g, "%20");
    var requestURL = "http://derbynames.gravityworksds.com/"
        + "DerbyNamesService.svc/DerbyNames?filter="
        + "League%20eq%20" + teamName + "*";
    return getData(requestURL);
}
```

The getData function is a generic HTTP request for data from the web service:

```javascript
function getData(url) {
    var httpReq = new XMLHttpRequest();
    try {
        httpReq.open("GET", url, false);
        httpReq.setRequestHeader("Content-Type", "text/xml; charset=utf-8");
        httpReq.setRequestHeader("Pragma", "cache");
        httpReq.setRequestHeader("Cache-Control", "no-transform");
        httpReq.send(null);

        if (httpReq.readyState == 4 && httpReq.status == 200) {
            var responseText = httpReq.responseText;
            return responseText;
        } else {
            return null;
        }
    } catch (ex) {
        alert(ex.get_Description());
        return null;
    }
}
```

## Appending the Roster Data to the Unordered List

The data is passed into appendRosterDataOnScreen as raw JSON text. Using the JavaScript eval function, the JSON is converted into objects containing the roster information. Once the data is in objects, you can loop over them and build the HTML list items that will be injected into the unordered list.

```
function appendRosterDataOnScreen(data, listName, skipheader) {
    var dataItems = eval("(" + data + ")");
    var singleItem = "";
    var list = jQuery("#" + listName).find("ul");
    for (var i = 0; i < dataItems.length; i++) {
        if (skipheader == null) {
            var headerValue = dataItems[i].Name.substring(0, 1);
            if (m_headerlist.indexOf(headerValue) >= 0) {
                headerValue = "";
            } else {
                m_headerList.push(headerValue);
                list.append("<li class='letterheader'>" + headerValue + "</li>");
            }
        }
        singleItem = "<li title='" + dataItems[i].Name + "'>" + dataItems[i].Name + "</li>";
        list.append(singleItem);
    }
}
```

## Team Names

For the team names, you want to have the ability for the user to select the team, and have the roster for the team load. To accomplish that you create an anchor tag around the list item, linking to the roster page with a query parameter of the team name for which you want to load the roster.

```
function appendLeagueDataOnScreen(data, listName, skipHeader) {
    var dataItems = eval("(" + data + ")").d;
    var singleItem = "";
    var list = jQuery("#" + listName).find("ul");

    for (var i = 0; i < dataItems.length; i++) {
        if (skipHeader == null) {
            var headerValue = dataItems[i].LeagueName.substring(0, 1);

            if (m_headerList.indexOf(headerValue) >= 0) {
                headerValue = "";
            }
            else {
                m_headerList.push(headerValue);
                list.append("<li class=\"letterheader\">" +
                    headerValue + "</li>");
            }
        }

        var leagueName = dataItems[i].LeagueName.replace(/ /g, "%20");
        singleItem = "<a href=\"roster.html?LeagueName=" + leagueName + "\">"
            + "<li title=\"" + dataItems[i].LeagueName + "\">" +
            dataItems[i].LeagueName + "</li></a>";
        list.append(singleItem);
    }
}
```

## Installing Signing Keys from the Command Line

If the Eclipse BlackBerry JDE plug-in is not installed, then signing keys can be installed from the command line using the Signature Tool, which is installed with the BlackBerry WebWorks Packager. This Signature Tool is the same tool that is invoked from the Signature Tool settings in the Eclipse plug-in. You will need to know the full path of the .csi file.

From the command prompt, enter the following command and follow the steps presented:

```
java -jar SignatureTool.jar <.csi file path>
```

## OTHER USEFUL BLACKBERRY THINGS

The example projects up to this point have provided the basics for developing a BlackBerry app using both Java and WebWorks. These apps cover getting data from a web service and displaying it on the screen, which is a large part of mobile app development. By no means do we feel we have
