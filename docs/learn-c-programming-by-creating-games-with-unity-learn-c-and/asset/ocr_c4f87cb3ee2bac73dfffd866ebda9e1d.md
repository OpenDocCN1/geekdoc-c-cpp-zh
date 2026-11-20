"My Color is and "My Color is

Now that this is working, there is a last thing that we could do to simplify our code: instead of using the switch loop, we could, instead, use an array of string variables that define the color of each of the cubes.

Let's see how this can be done:

Please add the following code at the start of the class

```
private string [] colors = {"BLUE", "RED", "YELLOW",
"GREEN"};
```

In the previous code, we define an array of string values called colors and we also initialize this array with the corresponding strings values.

Please add the following method to the class called

```
public void displayColor3()
{
Debug.Log("My Color is "+colors[color]);
}
```

In the previous code:

We define a public method called
In this method we display the color of the current cube.
To do so, we use the member variable color as an index to select the corresponding string in the array called For example, if we have created a blue cube, its member variable color should be equal to so, the corresponding string would be located at the index 0 in the array called which corresponds to the string