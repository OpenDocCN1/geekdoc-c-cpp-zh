document.getElementsByClassName is supported in all the major modern browsers, but was only supported in Internet Explorer 9 and later.

# Query Selectors

The document.querySelector() method allows you to use CSS notation to find the first element in the document that matches that matches a CSS selector provided as an argument. If no elements match, it will return null.

The document.querySelectorAll() method also uses CSS notation but returns a node list of all the elements in the document that match the CSS query selector. If no elements match, it will return an empty node list.

These are both very powerful methods that can emulate all the methods discussed, as well as allowing more fine-grained control over which element nodes are returned.

![](bbox=[0.12, 0.44, 0.88, 0.55])

For example, the following could be used instead of document.getElementById():

```
document.querySelector('#bats');
<< li class="vigilante hero"
~ id="bats">Batman</li>
```

And this could be used instead of document.getElementsByClassName:

```
document.querySelectorAll('.hero');
<< NodeList [<li class="hero">, <li
~ id="bats">, <li class="hero">]
```