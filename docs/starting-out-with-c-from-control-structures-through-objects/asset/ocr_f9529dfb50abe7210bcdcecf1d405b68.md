When any of the events listed in Table A-3 occur, your Alice world can perform an action in response to that event, such as calling a method.

At the top right of the screen in the Alice environment, you see an area labeled Events, as shown in Figure A-30. This area is called the Events Editor. When you create an Alice world, a tile appears in the Events Editor that reads as follows:

```
When the world starts, do world.my first method
```

This tile specifies that when the world starts, the method world.my first method will be executed. The left portion of the tile shows the name of an event, When the world starts, and the right portion of the tile is a drop-down box that shows the name of the method that will be executed when the event occurs. You can click the down arrow on the drop-down box to select a different method. Any method that is selected in this tile will be automatically executed when the world starts.

# Figure A-30 The Events Editor

![](bbox=[0.14, 0.39, 0.85, 0.55])

The process of responding to an event is commonly called handling the event. In order for an Alice world to handle an event, a tile for that event must appear in the Events Editor. When a world is first created, the only tile that appears in the Events Editor is for the When the world starts event. If you want the world to handle any other events, you must create a new tile for the event in the Events Editor. To create a new event tile, you click the create new event button, as shown in Figure A-30. A menu of available events will appear next. You select the event that you want to handle from this menu. A tile for the event will then be created in the Events Editor.

Most event tiles require that you specify additional arguments, such as the method that you want to execute in response to the event. A method that is executed in response to an event is commonly referred to as an event handler. For example, the event tile that is shown in Figure A-30 specifies that when the world starts, world.my first method is called. The method world.my first method is the event handler.

Figure A-31 shows another example of an event tile. Assume that this tile appears in a world that has an object named fridge (a refrigerator object). The event tile specifies that when the mouse is clicked on the fridge object's fridgeDoor subpart, the fridgeDoor will turn left 0.25 revolutions.