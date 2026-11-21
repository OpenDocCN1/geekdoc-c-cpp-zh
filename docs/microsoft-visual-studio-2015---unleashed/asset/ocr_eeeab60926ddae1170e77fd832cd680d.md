# Confirm User Action

You can use the confirm method to confirm whether a user wants to take a given action. This displays a dialog with an OK and Cancel button. The results are returned as true if the user presses OK. The following shows an example.

Click here to view code image

```
var isConfirmed = window.confirm('Are you sure?');
if (isConfirmed) {
    //Do something on true.
}
```

# Open (and Close) a New Window

The window.open method allows you to create a new browser window. When you do, you can load a page in the window. You can also set properties of the window itself, such as height and width. The following shows opening a new window and loading an About page.

Click here to view code image

```
var newWin = window.open("home/about", "newWin",
    "width=400, height=500", false);
newWin.focus();
```

You can then close the window using the window.close method. For example, you might add an anchor tag to the About page (as loaded in the prior example). This anchor tag can get set to call the window.close method, as in the following.

Click here to view code image

```
<a href="javascript:this.window.close();">Close</a>
```

# Open a Window Relative to Another Window

The window object provides information on positioning. This includes determining the active windows left and top coordinates relative to the current screen. The following code shows an example of using this information to open a new window slightly offset inside the parent window.

Click here to view code image

```
var winWidth = 400;
var winHeight = 500;
var left = (window.screenLeft + 50);
var top = (window.screenTop + 50);
window.open('home/about', 'newWin', 'resizable=no,' +
    'width=' + winWidth + ', height=' + winHeight +
    ', top=' + top + ', left=' + left, false);
```

These are just a few of the things you can do using the window object. The window object also provides access to a number of child objects. These objects offer even more core features for manipulating the browser. For example, the screen object allows you to get the height and width of the screen, excluding the user's task bar (as availHeight and availWidth). Figure