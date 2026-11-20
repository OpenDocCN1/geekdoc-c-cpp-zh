```
onceParagraph.style.backgroundColor = 'pink';
onceParagraph.removeEventListener('click', remove);
}
```

This adds a click event listener to a paragraph element, but then removes it in the callback function named remove. This means it will only be called once (try clicking on it again and nothing happens).

> **Using Anonymous Functions**
> 
> Note that you shouldn't use anonymous functions as an argument to `addEventListener()` if you want to remove it later. This is because there needs to be a reference to the same function name in the arguments of `removeEventListener()`.

# Stopping Default Behavior

Some elements have default behavior associated with certain events. For example, when a user clicks on a link, the browser redirects to the address in the href attribute and a form is submitted when the user clicks on the Submit button.

preventDefault() is a method of the event object that can be used inside the callback function to stop the default behavior happening. To see an example, add the following line to the events.html file:

```
<p>
<a id="broken" href="https://sitepoint.com">Broken Link</a>
</p>
```

Then add the following event listener inside the main.js file:

```
const brokenLink = document.getElementById('broken');
brokenLink.addEventListener('click', (event) => {
```