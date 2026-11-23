```
function appendAllLeagueDataOnScreen(data, searchTerm, listName) {
    var dataItems = eval("(" + data + ")").d;
    var singleItem = "";
    var list = jQuery("#" + listName).find("ul");

    for (var i = 0; i < dataItems.length; i++) {
        singleItem = "<a href=\"League.html\" id=\"dataItems[i].LeagueName + \">"
        singleItem += "<li title=\""
        singleItem = singleItem + dataItems[i].LeagueName + ">";
        singleItem += singleItem + dataItems[i].LeagueName + "</li></a>";

        list.append(singleItem);
    }

    if(dataItems.length == 50) {
        if(searchTerm === "") {
            singleItem = "<a href=\"#\" id=\"btnGetMore\" onclick=\"LoadMorePushed()\">*"
            singleItem += singleItem + "<li id=\"liAddMore\">Load More</li></a>";
        } else {
            singleItem = "<a href=\"#\" id=\"btnGetMore\""
            onclick=\"LoadMoreSearchPushed('" + searchTerm + "');\"
            singleItem += "<li id=\"liAddMore\">Load More</li></a>";
        }
        list.append(singleItem);
    }
}
```

Figure 11-27 shows the index page rendering a list of roller derby teams.

Now that you have the leagues set up as a list of links to a league .html page, you can use CSS to change the links to look more like the native OS list items. You can set the .list-style to none and the list-style-type to none, which will remove the bullets. When you set text-decorations to none for the anchor tabs, the links will no longer be underlined.

```
ul {
    list-style:none;
    padding:0;
    margin:0;
    width:100%;
    text-align:left;
}

li {
    margin:5px 0;
    padding:3px 7px 7px 7px;
    border-bottom:1px solid #ddd;
    list-style-type:none;
    font-size:15px;
    font-weight:bold;
    margin-right:10px;
}
```

![](bbox=[0.734, 0.55, 0.93, 0.856])

FIGURE 11-27: List of derby teams rendered on an iPhone