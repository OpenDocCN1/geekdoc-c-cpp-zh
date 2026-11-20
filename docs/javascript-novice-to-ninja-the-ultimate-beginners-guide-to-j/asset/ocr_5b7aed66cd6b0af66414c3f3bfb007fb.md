This can be made simpler by using the textContent property that every element object has. This will add a text node to an element without the need to append it, so the code above could have been written as the following:

```
const flash = document.createElement('li');
flash.textContent = 'Flash';
```

While this has cut the number of steps from three down to two, it can still become repetitive, so it's useful to write a function to make this easier. This is what we'll do next.

# A Function To Create Elements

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