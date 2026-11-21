```
var list = document.getElementById('navbar');

for (var i = 0; i < list.childNodes.length; i++) {
var listItem = list.childNodes[i];
if (listItem.nodeName == 'LI') {
//Do something with each list item ...
alert(listItem.textContent);
}
}
```