# Note

Everything discussed here is supported in the current version of modern browsers. However, there are some spotty support issues through the years. If you are using DOM methods, you should determine your target browsers fist. You should then verify support for your usage and test against your targets.

# Select a Single Node

There are two primary methods for selecting a single node from the DOM. The first, getElementById, uses the unique nature of the id attribute to find an element based on its ID value. This is often the easiest method for finding a single node in the DOM. For example, the following JavaScript returns the node representing <div id="header"> from Listing 18.1.

Click here to view code image

```
var divh = document.getElementById('header');
```

The second method for accessing a single node is querySelector. This method allows you to write specific CSS selectors to find the first matching element in the DOM. There may be more than one matching element, however, this method returns the first (if you need them all, see querySelectorAll). For example, to find a node using its ID, you can use the hash (#), as in the following.

Click here to view code image

```
var divh = document.querySelector('#header');
```

There are many such query selectors. Let's examine a few more. To get the <h1> in Listing 18.1 by CSS class name, you would write the following.

Click here to view code image

```
var hTitle = document.querySelector('.pageTitle');
```

You can use querySelector to get even more specific in your selection. For example, the following looks for an <h1> tag with the CSS class .pageTitle inside a <div> tag.

Click here to view code image

```
document.querySelector('div > h1.pageTitle')
```

You can also find a form element on your page. For example, if you were searching for the <input> of type checkbox that is checked, you might write this.

Click here to view code image

```
document.querySelector('#myform input[type="checkbox"]:checked')
```

You can use document.querySelector to select against the entire document. However, you can also use this method from a node to search only within that node. For example, the following uses getElementById to find the header node. You can then use querySelector to search within that