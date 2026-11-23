The getParameterByName function uses some regular expression magic to filter out and return the requested parameter:

```
```javascript
function getParameterByName(name) {
    var name = name.replace(/[[]/,\\\\\[).replace(/[\]]/,\\\\\]);
    var regexS = "[\\?&]" + name + "=([^&#]*)";
    var regex = new RegExp(regexS);
    var results = regex.exec(window.location.href);
    if (results == null)
        return "";
    else
        return decodeURIComponent(results[1].replace(/\+/g, " "));
}
```
```

If a parameter was not passed in, you default to requesting the Lansing Derby Vixen data and bind it to your unordered list:

```
```html
<script type="text/javascript">

    var leagueName = getParameterByName("*LeagueName*");
    if (leagueName == "") {
        leagueName = "Lansing Derby Vixens";
        jQuery("#lnkRoster").text(leagueName);
    }

    appendRosterDataOnScreen(getDerbyNames(leagueName),
        "RosterList", true);

</script>
```
```

In the example, two functions are required to get the roster information from the web service. The getDerbyNames function takes in the name of the team for which you want to receive the roster, and builds the URL to the web service:

```
```javascript
function getDerbyNames(teamName) {
    teamName = teamName.replace(/ /g, "%20");
    var requestURL = "http://derbynames.gravityworksds.com/"
        DerbyNamesService.svc/DerbyNames?filter=
        League%20eq%20" + teamName + "*";
    return getData(requestURL);
}
```
```

The getData function is a generic HTTP request for data from the web service:

```
```javascript
function getData(url) {
    var httpReq = new XMLHttpRequest();
    try {
        httpReq.open("GET", url, false);
        httpReq.setRequestHeader("Content-Type", "text/xml; charset=utf-8");
        httpReq.setRequestHeader("Pragma", "cache");
    }
}
```
```