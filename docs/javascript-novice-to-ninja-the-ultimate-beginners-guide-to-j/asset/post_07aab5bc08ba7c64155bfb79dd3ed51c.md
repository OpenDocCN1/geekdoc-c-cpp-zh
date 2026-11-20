
## classList and Older Versions of IE

Unfortunately, the classList property is only available in Internet Explorer version 10 and above, so if you want to support older versions of Internet Explorer, you could create a function that will add an extra class to an element, rather than just replace the current class. The addClass function takes the element and the new class name to be added as parameters. It uses a simple if block to check if the value of the element's className property is true. If it is, it will append the new class to the end of the current class; otherwise, it will simply set the new class as the element's class:

```
function addClass(element,newClass){
if (element.className) {
element.className = element.className + ' ' + newClass;
} else {
element.className = newClass;
}
return element.className;
}
```

Let's test this out on the wonderWoman element, which already has a class of hero:

```
addClass(wonderWoman,'warrior');
<< "hero warrior"
```

## Creating Dynamic Markup

So far we've looked at how to gain access to different elements of a web page and find out information about them. We've also looked at how to change the attributes of elements. In this section, we're going to learn how to create new elements and add them to the page, as well as edit elements that already exist and remove any unwanted elements.

## Creating An Element

The document object has a createElement() method that takes a tag name as a parameter and returns that element. For example, we could create a new list item as a DOM fragment in memory by writing the following in the console:

```
const flash = document.createElement('li');
```

At the moment, this element is empty. To add some content, we'll need to create a text node.

## Creating a Text Node

A text node can be created using the document.createTextNode() method. It takes a parameter, which is a string containing the text that goes in the node. Let's create the text to go in our new element:

```
const flashText = document.createTextNode('Flash');
```

Now we have an element node and a text node, but they are not linked together — we need to append the text node to the paragraph node.

## Appending Nodes

Every node object has an appendChild() method that will add another node (given as an argument) as a child node. We want our newly created text node to be a child node of the list element node. This means that it's the flash object that calls the method, with flashText as its argument:

```
flash.appendChild(flashText);
```

Now we have a <li> element that contains the text we want. So the process to follow each time you want to create a new element with text content is this:

- 1. Create the element node
- 2. Create the text node
- 3. Append the text node to the element node

This can be made simpler by using the textContent property that every element object has. This will add a text node to an element without the need to append it, so the code above could have been written as the following:

```
const flash = document.createElement('li');
flash.textContent = 'Flash';
```

While this has cut the number of steps from three down to two, it can still become repetitive, so it's useful to write a function to make this easier. This is what we'll do next.

## A Function To Create Elements

When we created our new list item element, all we specified was the type of tag and the text inside it. These will form the parameters of our function. The function will then perform the two steps we used to create the new element, and then return that element:

```
function createElement (tag,text) {
const el = document.createElement(tag);
el.textContent = text;
return el
}
```

Let's try it out by creating another new list item element:

```
const aquaman = createElement('li','Aquaman');
```

We can now create new elements in a single line of code rather than three. It's time to add these new elements to our example page.

## Adding Elements to the Page

We have already seen the appendChild() method. This can be called on a node to add a new child node. The new node will always be added at the end of any existing child nodes. The following example will add the flash element we created above to the end of the <ul> element, as shown below:

```
heroes.appendChild(flash);
```

![](img/e25e4472c1fc278a7ec6b680e8bc627d_258_0.png)

6-6. Append child

The appendChild method is useful as you’ll often want to add a new element to the bottom of a list. But what if you want to place a new element in between two existing elements?

The insertBefore() method will place a new element before another element in the markup. It’s important to note that this method is called on the parent node. It takes two parameters: the first is the new node to be added, and the second is the node that you want it to go before (it’s helpful to think that the order of the parameters is the order they will appear in the markup). For example, we can place the aquaman element that we created earlier before the wonderWoman element with the following line of code:

```
heroes.insertBefore(aquaman, wonderWoman);
```

This will produce the output shown below.

![](img/e25e4472c1fc278a7ec6b680e8bc627d_259_0.png)

6-7. Insert before

The appendChild() and insertBefore() methods can be used to move markup that already exists in the DOM as well. This is because a reference to a single DOM element can only exist once in the page, so if you use multiple inserts and appends, only the last one will have an effect. If an element is required to appear in several different places in the document, it would need to be cloned before each insertion.

This can be seen by using the appendChild() method on the wonderWoman element. Since it already exists, it just moves its position to appear at the end of the <ul> element, as shown below:

```
heroes.appendChild(wonderWoman);
```

![](img/e25e4472c1fc278a7ec6b680e8bc627d_260_0.png)

6-8. Moving an existing node

Somewhat annoyingly, there is no insertAfter() method, so you need to ensure you have access to the correct elements to place an element exactly where you want it.

## Remove Elements From a Page

An element can be removed from a page using the removeChild() method. This method is called on the parent node and has a single parameter, which is the node to be removed. It returns a reference to the removed node. For example, if we wanted to remove the aquaman element, we would use the following code:

```
heroes.removeChild(aquaman);
<< <li>Aquaman</li>
```

As you can see below, it's been removed.

![](img/e25e4472c1fc278a7ec6b680e8bc627d_261_0.png)

6-9. Remove a child node

Because we have a reference to the element, we can easily put it back into the document if we need to:

```
heroes.appendChild(aquaman);
```

## Replacing Elements on a Page

The replaceChild() method can be used to replace one node with another. It's called on the parent node and has two parameters: the new node and the node that is to be replaced. For example, if we wanted to change the content of the <h1> tag that makes the title of the page, we could replace the text node with a new one, like so:

```
const h1 = document.getElementById('title');
const oldText = h1.firstChild;
const newText = document.createTextNode('Justice League of America');
```

```
h1.replaceChild(newText, oldText);
```

The figure below shows that the text has now changed to 'Justice League of America'.

![](img/e25e4472c1fc278a7ec6b680e8bc627d_262_0.png)

6-10. Replacing an element

## innerHTML

The innerHTML element property was standardized as part of the HTML5, although it was already supported by all the major browsers. It returns all the child elements of an element as a string of HTML. If an element contains lots of other elements, all the raw HTML is returned. In the following example, we can see all the HTML that contained inside the <ul> element with the id of roster:

```
heroes.innerHTML = `
<li class="hero">Superman</li>
<li class="vigilante hero" id="bats">Batman</li>
`;
```
