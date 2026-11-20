counting. Therefore, the first item in the boxes array is the 0th or zeroth item, not the first. It's important to notice that when dealing with arrays, you use square brackets.

```
void Start ()
{
    boxes = new GameObject [numBoxes];
    for (int i = 0; i < numBoxes; i++)
    {
    }
}
```

Right after we initialize the boxes array, we should write the for loop. Then we'll create a new box game object and assign it to the boxes.

```
void Start ()
{
    boxes = new GameObject [numBoxes];
    for (int i = 0; i < numBoxes; i++)
    {
        GameObject box =
            GameObject.CreatePrimitive(PrimitiveType.Cube);
        boxes [i] = box;
    }
}
```

Notice the notation being used for boxes. The boxes[i] indicates the slot in the array we're assigning the box to just made. When the i = 0, we're putting a box into boxes[0]; when i = 1, we're assigning the box to boxes[1] and so on.

Items in the array are accessed by using a number in the square brackets. To check that we're doing everything right, let's run the code and check if the array is populated with a bunch of cube primitives just as we asked. Therefore, if you want to get some information on the fourth cube, you should use boxes[3]; again the 0th, pronounced "zeroth," item makes it easy to forget the index in the array we're referring to.

![](bbox=[0.305, 0.605, 0.695, 0.835])

So far this is promising. We created an array called boxes with 10 items. Then we wrote a for loop that creates a box on every iteration and then adds that box into a numbered slot in the boxes array. This is working well. Arrays lend themselves very well for iterating through.

We need to match the variable type with the type that's inside of the array. Because the array boxes[] is filled with type GameObject, we need to use GameObject on the left of the in keyword. To the right of the in keyword is the array we're going to iterate through.