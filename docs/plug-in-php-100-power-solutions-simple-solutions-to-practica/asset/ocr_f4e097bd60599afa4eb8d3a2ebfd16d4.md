Figure 3-2 Using $() to change the background colors of some divs

![](bbox=[0.29, 0.11, 0.85, 0.26])

# ## About the Plug-in

The $() plug-in is similar to O() with the exception that instead of referencing an object, that object's style subobject is accessed. Also, since events are not used by it there is no need to check for them in this function. It accepts the following arguments:

+   - **id** This can be a string containing the ID of an object, an object, or even an array containing several objects and/or object IDs. If none of the optional arguments are also provided then the function returns the style subobject of the object (or objects) represented by id. If there are optional arguments, then the purpose of the function changes to assign the value in value to the property in property of the style subobject of the object (or objects) in id.
+   - **property** This optional string argument can contain the name of a property belonging to the style subobject of the object (or objects) in id that requires modifying.
+   - **value** If this optional argument is set it represents the value to be assigned to the property in property of the style subobject of the object (or objects) in id. Both the property and value arguments must have values, otherwise $() will simply return the style subobject of the object (or objects) in id.

# ## Variables, Arrays, and Functions

| tmp[] | Array holding the result of processing the id array |
| --- | --- |
| j | Integer loop variable for indexing into id |
| style | Style subobject |
| push() | Function to push a value onto an array |
| try() | Function to run a function passing an any error to a matching catch() statement |
| catch() | Function called when a try() statement fails |
| O() | Plug-in 1, the main "object" function. Since O() or $() are both used by almost all plug-ins, this is the last time either will be listed in a "Variables, Arrays, and Functions" section. |