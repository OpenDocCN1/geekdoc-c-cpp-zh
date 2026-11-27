that is currently open in the editor. When you create a new world Alice automatically creates an empty method named world. my first method. By default, this method is automatically executed when you play the world.

In Figure A-19 notice that a group of tiles appears at the bottom of the Method Editor. Each of these tiles is an instruction that you can place in the method. Table A-2 describes the instructions represented by these tiles.

# Table A-2 Alice instructions

| Instruction | Description |
| :--- | :--- |
| Do in order | You place other instructions inside a Do in order instruction. The instructions that you place inside a Do in order instruction are executed in the order that they appear. |
| Do together | You place other instructions inside a Do together instruction. The instructions that you place inside a Do together instruction are executed simultaneously. |
| If/Else | The If/Else instruction tests a condition, which is anything that gives a true or false value. If the value is true, then one set of instructions is executed. If the value is false, then a different set of instructions is executed. |
| Loop | The Loop instruction causes one or more other instructions to repeat a specific number of times. |
| While | The While instruction causes one or more other instructions to repeat as long as a condition is true. |
| For all in order | The For all in order instruction steps through the items in a list, one item at a time, performing the same operation on each item. |
| For all together | The For all together instruction performs the same operation on all the items in a list simultaneously. |
| Wait | The Wait instruction causes the method to pause for a specified number of seconds. |
| print | The print instruction displays a message in a special area at the bottom of the World Running... window. |
| // | The // tile allows you to insert a comment into a method. |

In Alice you place instructions in a method by dragging tiles into the Method Editor. For example, if you want to place a Wait instruction in the method that you are currently writing, you simply click and drag the Wait tile into the Method Editor, as shown in Figure A-20. When you drop the tile (by releasing the mouse button) the Wait instruction will be created in the method.

In addition to using the instructions that you see at the bottom of the Method Editor, you can also create instructions that execute an object's primitive methods. Once you have added an object to a world, you can see tiles for all of the methods that the object can perform by doing the following: