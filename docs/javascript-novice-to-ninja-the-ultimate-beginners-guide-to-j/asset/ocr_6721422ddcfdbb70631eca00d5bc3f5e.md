```
event.preventDefault();
console.log('Broken Link!');
});
```

This will stop the page redirecting to the page specified in the href#39; attribute, and show a message in the console instead.

> ### Think Carefully Before Using preventDefault()
> 
> Make sure you think carefully before using preventDefault() to change default behavior. Users will expect certain behaviors, and preventing them may cause confusion.
> 
> Some events do not allow the default behavior to be prevented. This can vary from browser to browser, but each event object has a property called cancelable that returns false if it cannot be prevented.
> 
> You can also see if the default behavior has been prevented by checking the defaultPrevented property.

# Event Propagation

When you click on an element, you are actually clicking on all the elements it's nested inside of. To illustrate this, add the following piece of HTML to the events.html file:

```
<ul id='list'>
<li>one</li>
<li>two</li>
<li>three</li>
</ul>
```

If you click on one of the <li> elements, you're also clicking on the <ul>, <body> and <html> elements. An event is said to propagate as it moves from one element to another.