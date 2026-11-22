# Figure 3-8 The image and the second sentence cannot be dragged or selected.

![](bbox=[0.29, 0.11, 0.84, 0.29])

section of text that is being selected, while the second sentence is not selectable. The GIF image is also undraggable.

# About the Plug-in

This plug-in takes three arguments and, depending on their values, either prevents or enables certain events to occur. The arguments are as follows:

+   - **id** The ID of an object, such as a div or span section of HTML, a GIF image, or any other object

+   - **type** This argument can have one of three string values: 'drag', 'select', or 'both'. If the value is 'drag', then the object referred to by id will either be prevented from being dragged or allowed to be dragged, depending on the value of onoff. If it is 'select', then the selection of text will be either prevented or allowed, depending on the value of onoff. If it is 'both', then both these events will be either prevented or allowed.

+   - **onoff** This argument should be either true or false; alternatively, the values 1 or 0 are acceptable. The values true or 1 mean the event (or events) in the variable type are prevented. If onoff is false or 0 then the event (or events) are allowed.

# Variables, Arrays, and Functions

| ondragstart | Event of the object passed in id |
| :--- | :--- |
| onselectstart | Event of the object passed in id |
| onmousedown | Event of the object passed in id |
| MozUserSelect | Property of the object passed in id (only used by Mozilla-based browsers such as Firefox) |

# How It Works

The plug-in code is divided into two main sections. In the first, the drag event of the object referenced by id is managed, while the second half is for handling the id object's select event. Each of these halves is again split into two parts. In the first half of each, the events it handles are prevented, while the second half is for re-enabling an event after it has been disabled.