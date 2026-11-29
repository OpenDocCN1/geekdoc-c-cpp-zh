```
// create a new <h2> node
var newHeading = document.createElement("h2");
newHeading.style.color = "green";
newHeading.innerHTML = "This is a heading";
```

# Example 9.42 Creating a new DOM node object

Just creating a node won't make it appear on the page, though. You must explicitly add the newly created node to the page by adding it to the child list of some existing element on the page. DOM element objects have the following methods for changing their children lists, listed in Table 9.15.

| Method Name | Description |
|---|---|
| appendChild(node) | places given node at the end of this node's child list |
| insertBefore(new, old) | places given new node in this node's child list just before old |
| removeChild(node) | removes given node from this node's child list |
| replaceChild(new, old) | replaces given child with new node |

# Table 9.15 DOM node methods for adding nodes

The code in Example 9.43 adds a paragraph to an existing div each time a button is clicked.

```
<div id="paragrapharea">
<button id="add">Add a paragraph</button>
</div>
```

```
window.onload = function() {
var button = document.getElementById("add");
button.onclick = addParagraphClick;
};
```

```
function addParagraphClick() {
var paragraph = document.createElement("p");
paragraph.innerHTML = "All work and no play makes Jack a dull boy";
var area = document.getElementById("paragrapharea");
area.appendChild(paragraph);
}
```

![](bbox=[0.08, 0.7, 0.9, 0.81])

# Example 9.43 Adding a node to the page