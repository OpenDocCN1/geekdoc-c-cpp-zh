![](bbox=[0.16, 0.09, 0.87, 0.38])

FIGURE 12.23 Sequential arrangement of two userforms.

elements placed on it are objects. There are a myriad of properties associated with each object that are displayed and adjusted in the Properties Window of the VBE.

Event handler VBA code is commonly associated with the command buttons to respond to their selection/click, but it can be associated with a change in any object. The size of the userform can be adjusted to accommodate more or fewer objects, but some judgment must be applied to make the layout attractive and manageable by the user. This is especially true if too many objects are placed.

As applications become extensive, they call for more than one userform. Figure 12.23 shows a sequential arrangement of two userforms. A command button click on one form initiates an event handler that activates a second userform and typically deactivates the first. A challenge we have to face and overcome is that information associated with the first userform is typically needed in the second. Again, with judgment applied, most applications involve a few userforms but are not overwhelmed with too many.

As a first, simple example of a single userform application, we will consider the conversion of temperature from one scale to another, including °C, °F, K, and °R. The relationships we want to implement are summarized as

```
°F = 1.8°C + 32   K = °C + 273.15   °R = °F + 458.67
```

plus, corresponding derived relationships, such as °R = 1.8K. The design of the userform layout is shown in Figure 12.24.

There are many alternative designs for this userform. One would be to remove the Convert button and have an output textbox that always shows the converted