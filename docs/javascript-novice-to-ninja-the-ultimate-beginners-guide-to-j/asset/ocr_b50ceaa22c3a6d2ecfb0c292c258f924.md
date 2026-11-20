There are also the window.history.forward() and window.history.back() methods that can be used to navigate forwards and backwards by one page respectively, just like using the browser's forward and back buttons.

# Controlling Windows

A new window can be opened using the window.open() method. This takes the URL of the page to be opened as its first parameter, the window title as its second parameter, and a list of attributes as the third parameter. This can also be assigned to a variable, so the window can then be referenced later in the code:

```
const popup = window.open('https://sitepoint.com', 'SitePoint', 'width=400,height=400,resizable=yes');
```

![](bbox=[0.105, 0.425, 0.865, 0.735])

9-4. A popup window

The close() method can be used to close a window, assuming you have a reference to it:

```
popup.close();
```