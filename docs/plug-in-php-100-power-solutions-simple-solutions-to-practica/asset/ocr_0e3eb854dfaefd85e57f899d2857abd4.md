![](bbox=[0.229, 0.113, 0.771, 0.273])

FIGURE 5-5 Three button objects at the default opacity of 100 percent

# Variables, Arrays, and Functions

| opacity | The style.opacity property as used by most browsers |
| --- | --- |
| MozOpacity | The version of the opacity property used by Mozilla-based browsers such as Firefox |
| KhtmlOpacity | The version of the opacity property used on older versions of the Apple Safari browser |
| filter | Used to implement Microsoft's version of the opacity property (and many other properties too) |

# How It Works

This plug-in makes four different calls in turn because various browsers approach the subject of opacity in different ways. Fortunately, none of the methods clash with each other, so a lot of if...then...else code is not necessary.

The first line for most browsers (such as Opera, Google Chrome, and recent versions of Apple Safari) looks like this:

```
$(id, 'opacity', percent / 100)
```

![](bbox=[0.229, 0.705, 0.771, 0.865])

FIGURE 5-6 After being clicked, the buttons are at 25 percent, 50 percent, and 75 percent opacity.