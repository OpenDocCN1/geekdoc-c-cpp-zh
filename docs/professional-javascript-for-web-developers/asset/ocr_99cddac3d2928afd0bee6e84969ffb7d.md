```
})
)
)
```

Basically, this augmentation allows the event handler code to access other members of the same form without referencing the form element itself. For example:

![](bbox=[0.05, 0.23, 0.1, 0.28])

```
<form method="post">
  <input type="text" name="username" value="">
  <input type="button" value="Echo Username" onclick="alert(username.value)">
</form>
```

HTML5EventHandlerExample04.htm

Clicking on the button in this example results in the text from the text box being displayed. Note that it just references `username` directly.

There are a few downsides to assigning event handlers in HTML. The first is a timing issue: it's possible that the HTML element appears on the page and is interacted with by the user before the event handler code is ready. In the previous example, imagine a scenario where the `showMessage()` function isn't defined until later on the page, after the code for the button. If the user were to click the button before `showMessage()` was defined, an error would occur. For this reason, most HTML event handlers are enclosed in try-catch blocks so that they quietly fail, as in the following example:

```
<input type="button" value="Click Me" onclick="try(showMessage();)catch(ex){}">
```

If this button is clicked before the `showMessage()` function is defined, no JavaScript error occurs because the error is caught before the browser can handle it.

Another downside is that the scope chain augmentation in the event handler function can lead to different results in different browsers. The rules being followed for identifier resolution are slightly different amongst JavaScript engines, and so the result of accessing unqualified object members may cause errors.

The last downside to assigning event handlers using HTML is that it tightly couples the HTML to the JavaScript. If the event handler needs to be changed, you may need to change code in two places: in the HTML and in the JavaScript. This is the primary reason that many developers avoid HTML event handlers in favor of using JavaScript to assign event handlers.

> For more information on the disadvantages of HTML event handlers, please see Event Handler Scope by Garrett Smith (www.jibbering.com/faq/names/event_handler.html).