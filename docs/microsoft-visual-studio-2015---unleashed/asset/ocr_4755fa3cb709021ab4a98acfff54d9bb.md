```
//Add an HREF to the DOM.
var hlink = document.createElement("a");
hlink.href = "Map.html";
hlink.setAttribute('class', 'hlink');
```

```
//Create text for the link.
var linkTxt = document.createTextNode("Map new ride");
```

```
//Add text to the link.
hlink.appendChild(linkTxt);
```

```
//Create a list item and add the HREF.
var listItem = document.createElement("li");
listItem.appendChild(hlink);
```

```
//Find the list on the page.
var list = document.getElementById('navbar');
```

```
//Add the li link to the list.
navbar.appendChild(listItem);
```