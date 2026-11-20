```
liElement.addEventListener('click', (event) =>
console.log('Clicked on li',true);

// bubbling
ulElement.addEventListener('click', (event) =>
console.log('Clicked on ul',false );

liElement.addEventListener('click', (event) =>
console.log('Clicked on li',false );
```

# Stopping the Bubbling Phase

The bubble phase can be stopped from occurring by adding the event.stopPropagation() method into the callback function. In the following example, the event will fail to propagate as the third argument is false, which stops capturing, and the event.stopPropagation() method is called, which stops bubbling:

```
liElement.addEventListener('click', (event) => {
console.log('clicked on li');
event.stopPropagation(); }, false);
```

Now clicking on the first <li> element will only log one message, since the click event will not propagate to the <ul> element.

> > Be Careful Not to Stop Other Event Listeners Firing
> 
> Be very wary of using the stopPropagation() method to stop the bubble phase occurring. There may be other event listeners attached to elements further up the chain that won't fire as a result.

You can read more about event propagation on SitePoint7.