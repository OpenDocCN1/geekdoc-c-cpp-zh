
with the mouse. This is because the template projects already have movement code built in. You can control the Character with the W, A, S and D keys. You can also use the arrow keys to control the Character and the camera without the use of the mouse. Left and Right control the camera and Up and Down control the Character. Hitting the Space key causes the Character to jump. Spend some time running around in the level to get used to the template project. When ready to stop, hit the Escape key on your keyboard.

This shows just how easy it is to create a new project in Unreal Engine and have a functional game project already working and ready to play. You've play-tested the example game in the template project. Now it's time for you to learn how to move around in the world through the Viewport.

## Maneuvering in the World

We will now cover the basics of maneuvering throughout the level via the Viewport. If you click inside the Viewport with the left mouse button and drag the mouse from side to side, you will turn the camera. Notice the little red, blue and green widget at the bottom-left of the Viewport. This indicates the X, Y and Z directions of the world. Notice that you are changing the camera's orientation with respect to the X and Y directions, but the Z direction remains constant. Z represents the axis pointing upward. Left clicking and dragging the mouse forward and backward will result in moving the camera forward and backward in the level.

Right-clicking and dragging from side to side results in the same behavior as left-clicking and dragging side to side. Right-clicking and dragging forward and backward will result in looking up and down in the level. Notice that, as you do this, you will see the blue axis in the widget at the bottom-left of the Viewport changing as you change your orientation with respect to the Z axis.

Clicking both the left and right mouse buttons simultaneously while dragging the mouse from side to side will translate the camera left and right. Clicking and holding both left and right mouse buttons and dragging forward and backward will translate the camera up and down.

Using the above simple mouse maneuvering techniques allows you to explore the level and look at various areas of the map.

You can use the Up, Down, Left, and Right keyboard keys to translate throughout the world as well. If you are holding down either the left or the right mouse button, you can also use the W, A, S and D keys to do so as well. The E key will lift you straight up while the left or right mouse button is pressed, and the Q key will lower you straight down.

![](img/a1b5599f48baeb859393ce93e4e978a5_33_0.png)

Figure 1.11: The Translation Gizmo

Holding the left or right mouse button and pressing the C key will zoom in. As soon as you release the mouse button, the zoom will return to normal. The X key likewise will result in zooming out. The scroll wheel scales the world, resulting in a change in camera speed (optionally, you can adjust the camera speed with icons at the top-right of the Viewport).

With the basics of maneuvering down, let's cover object manipulation.

## Object Manipulation

All objects in the world are Actors. An Actor is an object that can be placed in a map (meshes, lights, cameras, etc.). Actors can be placed in the level by simply clicking and dragging them into the world from the Content Browser or the Modes panel.

Drag a light into the world by selecting the Lights tab in the Modes panel and finding a Point Light and dragging it in.

![](img/a1b5599f48baeb859393ce93e4e978a5_34_0.png)

Figure 1.10: Adding a Point Light

Objects in your game must be positioned and oriented so that the environment makes sense for the gameplay. Being able to move, rotate and scale objects will become natural and reflexive as you design your levels and environments in Unreal Engine. Operations are performed on objects that are currently selected. Left-click on an object in the world to select it. With an object selected, holding the SHIFT key and left-clicking on another item will result in multiple object selection. CTRL and clicking on objects adds and removes them from the current selection as well.

When you select an object, not only will it become outlined in yellow, but a 3D gizmo will appear at the center of the object. This gizmo will have a different appearance depending on the mode you are in for manipulating objects. The icons at the top-right of the Viewport allow you to change these modes. There are also hotkeys that allow you to switch between the modes: These are W for Translation Mode, E for Rotation Mode, and R for Scale Mode. The Space key cycles through them. We will now visit these modes in more detail.

### Translation Mode

The W key is the hotkey for translating objects, or moving them around in space. Select an object in the world. If you hover the mouse cursor over the gizmo, it will highlight. There are three arrows, each one corresponding to one of the coordinate axis directions. You can hover over an individual arrow and click and drag to move the object in that particular direction. For example, if you click and drag while selecting the green arrow, the object will only move back and forth in the Y direction. If you look toward the center of the gizmo, lines protrude from the arrows to form squares which connect each pair of arrows. The square formed between the red and green arrows can be hovered over, resulting in both the red and the green arrows to highlight simultaneously. Clicking and dragging when this happens results in moving the object in both the X and Y directions at the same time. The object will move around in the world, but its elevation, or Z coordinate, will not change. While moving the object, you can glance over at its Location values in the Details panel and see its X and Y coordinate values changing but its Z coordinate will remain unchanged. You can use these squares at the center of the Translation Gizmo to select any pair of coordinate axes.

If snapping is enabled, you will be moving the object around in the world by discrete increments. You can tell if snapping is enabled if the snapping icon for that object manipulation mode is highlighted at the top-right of the Viewport. It is usually best practice to keep snapping enabled. If you need very granular movement, lower the snapping value to 1 cm.

![](img/a1b5599f48baeb859393ce93e4e978a5_35_0.png)

Figure 1.12: Enabling Snapping

Next to each snap icon for each mode is a number icon with a dropdown arrow. For translation, this number signifies how many units the object will translate through space with each snapping increment. These are in Unreal units which are centimeters by default. For rotation, these values are in degrees, and for scale, these values represent a fraction of the original scale (i.e. scaling an object by 0.5 results in the object being half as big as its original size).

The right-most icon at the top-right of the Viewport adjusts the camera speed. Raising this value will result in more rapid movement throughout the world when maneuvering through it.

### Rotation Mode

With an object selected, you can switch to Rotation Mode by either clicking the appropriate icon at the top-right of the Viewport or hitting the E key. The Translation Gizmo will change to the Rotation Gizmo.

![](img/a1b5599f48baeb859393ce93e4e978a5_36_0.png)

Figure 1.13: The Rotation Gizmo

Clicking on one of the curved segments and dragging the mouse will result in rotating the object about the corresponding axis. As you rotate the object, you will see the amount of rotation you are applying to the object in degrees.

### Scale Mode

By selecting Scale Mode, either with the icon or with the hotkey, which is R, you will see the Scale Gizmo.

Clicking and dragging on one of the axes will scale the object in the corresponding direction. This is called non-uniform scaling.

![](img/a1b5599f48baeb859393ce93e4e978a5_36_1.png)

Figure 1.14: The Scale Gizmo

You will notice that there are line segments protruding from each axis similar to those in the Translation Gizmo, only they form triangles rather than squares near the center of the gizmo. Hovering over these allow you to select multiple axes simultaneously. You can also
