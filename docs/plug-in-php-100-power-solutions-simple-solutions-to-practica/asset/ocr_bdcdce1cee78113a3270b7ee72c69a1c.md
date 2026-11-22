Figure 3-9 These plug-ins make it easier to work in values of pixels.

![](bbox=[0.292, 0.113, 0.853, 0.303])

# About the Plug-ins

These plug-ins require an object's property to be passed to them. If NoPx() is passed a value, then the value returned will be that of the value less any 'px' suffix. If Px() is called, then the value returned is that of the value passed to the plug-in, combined with the suffix 'px'. In no case is any property actually changed by these plug-ins, as values are merely derived based on the properties, and it is up to you to use them as required. The plug-ins require the following argument:

+   * value The property to be modified

# Variables, Arrays, and Functions

| replace() | JavaScript function for replacing a subsection of a string |

# How They Work

The NoPx() function uses the JavaScript replace() function to replace any occurrences of 'px' in the string it is passed, and then returns the result, multiplied by 1 to ensure it is turned from a string into a number.

The Px() function adds the suffix 'px' to any value it is passed and then returns the result.

# How To Use Them

The NoPx() function is very simple in that all it does is replace the substring 'px' (if found) with the empty string in any string it is passed. Thus it can strip away the trailing 'px' suffix that many object properties have. For example, the style.marginLeft property is just one of many that end in 'px', so the following call will strip it out:

```
value = NoPx(s.id.marginLeft)
```

In this example the object referred to by id is passed to the S() function, which returns the style subobject. The marginLeft property is then appended to this and the resulting string value, which might look like '10px', for example, is then passed to the NoPx() function. In this case, it would return the number 10, which is then assigned to the variable value.