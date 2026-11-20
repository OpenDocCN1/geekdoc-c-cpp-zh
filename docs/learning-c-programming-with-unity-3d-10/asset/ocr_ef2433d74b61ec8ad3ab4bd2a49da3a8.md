Large database systems often have internal functions that accelerate sorting through arrays of data in more logical ways. Of course, if you're thinking about building a complex RPG, then multi dimensional arrays might play a role in how your character's items and stats are related to one another.

# 5.12 Array List

Fixed-sized arrays are great. When you create an array with 10 indices, adding an 11th score or more will be cause for some rethinking. You'd have to go back and fix your code to include another index. This would be very inefficient, to say the least. This is where an array list comes in handy. An ArrayList is initialized a bit differently from a more common fixed-sized array.

```
ArrayList alist = new ArrayList();
```

An ArrayList is a C# class that has special functions for building lists that allow for changes in the number of values stored. An ArrayList is not set to a specific size. Rather than having to pick an index to put a value into, we merely use the ArrayList function Add(); to increase the number of objects in the ArrayList. In addition, an array has a type associated with it.

An array like int[] numbers can store only a bunch of ints. An ArrayList can store any variety of object types. Another feature which we'll find out later is that an array, not an ArrayList, can have multiple dimensions, for instance, int[,] grid = new int[8,8];, which creates an 8 by 8 array. An ArrayList cannot be used like this.

The drawback with an ArrayList is the fact that we're not able to populate the list ahead of time. With the fixed-sized array, we've been getting to know thus far that we're able to assign each index a value ahead of time; for instance, consider the following:

```
public int[] numbers = new int[]{ 1, 3, 5, 7, 11, 13, 17};
```

We know that this statement will appear in the Inspector panel with seven numbers in a nice UI rollout. An array list doesn't allow for this behavior, as it needs to be created and then populated after its creation. The reason why Unity 3D allows us to assign values to objects in a scene is the scene file. The scene itself has had special data or metadata added to the scene. The scene now has specific bindings created to tie the data you've created to the class attached to an object.

To simulate this in a more common Windows app, you'd have to create a secondary file that stores specific settings. When the app is started, the settings need to be read in and then assigned to the classes as they are instantiated into the scene. Unity 3D has done much of the specific bindings for you, which allows your game to have scenes with arranged objects and unique settings for each object.

```
int i = 3;
alist.Add(i);
```

The identifier inherits the ArrayList member methods. The Add method is used to append a value to the end of the ArrayList object. The alist from the above code fragment is now an ArrayList with one item. With this, we're able to use the alist object.

```
print(alist[0]);
```

This statement will send 3 to the Console panel, as you might expect. In practice, the ArrayList type is often used to collect an unknown number of objects into something more manageable. Once we've gathered the objects we're looking for, it's easier to deal with the multitude of objects. Therefore, if there are between 0 and 100 zombies in a room, we can have different behaviors based on the number of zombies found. If we want to convert the ArrayList into a regular array, we'd need to do some copying from the ArrayList to the array.

In addition to allowing for any number of objects, we can also consume any variety of types in the array.