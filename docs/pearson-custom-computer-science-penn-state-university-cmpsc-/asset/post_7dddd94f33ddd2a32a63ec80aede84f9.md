
### Figure 13 An object subpart selected

![](img/ea048bc65e8ee21d98a0fbb890f80641_704_0.png)

This subpart is selected.

### Figure 14 Properties displayed in the Details Panel

![](img/ea048bc65e8ee21d98a0fbb890f80641_704_1.png)

## Primitive Methods

A method is a set of instructions that causes some action to take place. In Alice all objects have a common set of built-in methods for performing basic actions. These methods, which are known as primitive methods, cause objects to move, turn, change size, and do other fundamental operations.

While you are creating an Alice world you can immediately execute an object's primitive methods by right-clicking the object in the World View Window or the object's tile in the Object Tree. Then you select methods from the menu that appears. Another menu appears showing a list of methods that you can immediately execute in the World View Window. Figure 15 shows an example of these menus. Table 1 describes each of the primitive methods shown on the menu.

### Figure 15 Selecting a primitive method

![](img/ea048bc65e8ee21d98a0fbb890f80641_705_0.png)

### Table 1 Primitive methods

| Method Name | Description |
| :--- | :--- |
| move | This method causes the object to move up, down, left, right, forward, or backward. You specify the direction and distance that you want the object to move. |
| turn | This method causes the object to turn toward the left, right, forward, or backward. You specify the amount you want the object to turn in revolutions. |
| roll | This method causes the object to roll toward the left or the right. You specify the amount you want the object to roll in revolutions. |
| resize | This method changes the object's size by a specified amount. |
| say | This method causes a cartoon-like speech bubble containing a message to be displayed, as if the object were saying the message. |
| think | This method causes a cartoon-like thought bubble containing words to be displayed, as if the object were thinking the words. |
| play sound | This method plays a sound. You can specify one of the sounds that Alice provides or you can import any MP3 or WAV file. |
| move to | This method causes the object to move to another object. When the method completes, both objects' center points will be in the same location. |
| move toward | This method causes the object to move in the direction of another object. You specify the distance to move in meters. |
| move away from | This method causes the object to move away from another object. You specify the distance to move in meters. |
| orient to | This method orients the object in the same direction as another specified object. When this method executes, the object will turn so its up, right, and forward axes are aligned with the axes of the specified object. |
| turn to face | This method causes the object to turn so it is facing another object. |
| point at | This method is similar to the turn to face method, except the object will be tilted so its forward axis is "aiming" at the specified object's center point. |
| set point of view to | This method sets the object's point of view to that of another object. It is commonly used with the camera to move it to the location of another object and give a view from that object's point of view. |
| set pose | Alice allows you to position an object and its subparts in a certain way and then capture that as a pose. This method causes the object to assume a pose that was previously captured. |
| stand up | This method makes the object "stand up" by aligning the object's up axis with the world's up axis. |
| set color to | This method sets the object's color property to a specified color, making the object appear in that color. |
| set opacity to | This method sets the object's opacity property, which determines the object's transparency. You set this property to some value between 0 percent and 100 percent, where 0 is completely invisible and 100 is completely opaque. |
| set vehicle to | This method sets the object's vehicle property. The vehicle property couples the object with another object. When the other object moves, this object moves with it. |
| set skin texture to | This method sets the object's skin texture property. The skin texture property specifies a graphic image to be displayed on the object. |
| set fillingStyle to | The fillingStyle property determines how the object is displayed. It has three settings: solid, wireframe, and points. The default setting is solid, which causes the object to be displayed as a solid. When the fillingStyle property is set to wireframe, the object is displayed as a wire skeleton that you can see through. When the fillingStyle property is set to points, the object is displayed as a set of points. |

Most of the primitive methods require that you specify additional pieces of information. For example, the move method causes the object to move, and it requires that you specify two pieces of information: a direction and an amount. These pieces of information are known as arguments—pieces of information that a method requires in order for it to execute.

## Deleting Objects

You can delete an object in an Alice world by performing any of the following operations:

- Right-click the object in the World View Window and then select delete from the menu that appears
- Right-click the object's tile in the Object Tree and then select delete from the menu that appears
- Click and drag the object's tile from the Object Tree to the trashcan

## Modifying Objects in Scene Editor Mode

When you click the Add Objects button, which appears below the World View Window, Alice goes into scene editor mode, in which you can use the mouse to modify the objects in your Alice world. For example, you can use the mouse to move objects, resize objects, rotate objects, and copy objects. Figure 16 shows the location of the mouse mode buttons, which determine the action that can be performed with the mouse.

![](img/ea048bc65e8ee21d98a0fbb890f80641_707_0.png)

Figure 17 shows the purposes of the buttons. The following are brief descriptions of each:

- Move Freely—When this button is selected the mouse can be used to move an object freely in the world. Here are the actions that you can perform:
  - To move an object horizontally within the world you simply click and drag it
  - To move an object straight up or down, you hold down the Shift key while clicking and dragging the object
  - To rotate an object left or right, you hold down the Ctrl key while clicking and dragging the object
  - To tumble an object (rotate it left, right, forward, backward, or any combination of these directions), you hold down the Ctrl and Shift keys while clicking and dragging the object
- Move Up and Down—When this button is selected you can move an object straight up or straight down by clicking and dragging the object.
- Turn Left and Right—When this button is selected you can rotate an object toward the left or the right by clicking and dragging the object.
- Turn Forward and Backward—When this button is selected you can rotate an object forward or backward by clicking and dragging the object.
- Tumble—When this button is selected you can tumble an object by clicking and dragging the object. This means you can rotate the object right, left, forward, backward, or in any combination of these directions.
- Resize—When this button is selected you can make an object larger or smaller by clicking and dragging the object.
- Copy—When this button is selected you can make a copy of an object by clicking the object.

### Figure 17 The purposes of the mouse mode buttons

![](img/ea048bc65e8ee21d98a0fbb890f80641_708_0.png)

Notice that just below the buttons a check box labeled *affect subparts* appears. By default, this is not checked. When it is not checked the modifications that you make to an object using the *mouse mode* buttons are applied to the entire object. However, if you check the *affect subparts* check box, the modifications are applied only to one of the object's sub-parts.

## Single View and Quad View Modes

When Alice is in scene editor mode, you can switch the display of the world between single view mode and quad view mode. So far you have been using *single view mode*, which is the default display mode. In single view mode you have one view of the world—the World View Window. In *quad view mode* you have four views of the world: the World View Window, a view from the top, a view from the right, and a view from the front. Figure 18 shows an example of these views and points out the *quad view* button, which you click to switch to quad view mode.

### Figure 18 Quad view

![](img/ea048bc65e8ee21d98a0fbb890f80641_709_0.png)

You can use the mouse to modify objects in any of the views. If you look carefully at the *mouse mode* buttons while in quad view mode, you'll notice that the *Move Up and Down* button no longer appears because the right and front viewing windows support up and down movement. If you want to move an object up or down while in quad view mode, you simply select the *Move Objects Freely* button and then move the object up or down in either the right view or the front view.

You will also notice that two new buttons appear while in quad view mode: The *Scroll View* button and the *Zoom* button. Often, when you switch to quad view mode the objects in the world will not be fully visible in all of the views. To remedy this you can use the *Scroll View* button to scroll the top, right, or front view. To use the button, follow these steps:
