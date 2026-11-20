```
h1.replaceChild(newText, oldText);
```

the figure below shows that the text has now changed to 'Justice League of America'.

![](bbox=[0.14, 0.22, 0.83, 0.55])

6-10. Replacing an element

# innerHTML

The innerHTML element property was standardized as part of the HTML5, although it was already supported by all the major browsers. It returns all the child elements of an element as a string of HTML. If an element contains lots of other elements, all the raw HTML is returned. In the following example, we can see all the HTML that contained inside the <ul> element with the id of roster:

```
heroes.innerHTML =
<<"
<li class="hero">Superman</li>
<li class="vigilante hero"
↪ id="bats">Batman</li>
```