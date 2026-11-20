To see an example of this, change the `doSomething()` function in the `main.js` file to this:

```
function doSomething(event){
 console.log(event.type);
 }
```

Now refresh the events.html page in the browser and try clicking again. You should see the following appear in the console every time you click:

```
<< click
```

In the example, the `type` property is used to tell us that the type of event logged was a click event.

# # Parameter Naming

The parameter does not have to be called `event`. It can be given any legal variable name, although calling it `event` can make it easier to read the code. Many developers often abbreviate it to just `e`.

# # Types of Event

The `type` property returns the type of event that occurred, such as `click` in the previous example. The different types of events will be discussed in the next section.

# # The Event Target

The `target` property returns a reference to the node that fired the event. If you change the `doSomething()` function to the following, it will show a message in the console telling us the node that was clicked on: