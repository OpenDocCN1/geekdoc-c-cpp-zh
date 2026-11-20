This will set the size of the cube object's transform.localScale to the public Size variable on the x, y, and z axes. In the MoreScope class attached to the Camera, we'll add a new public variable called otherScale.

```
//Update is called once per frame
public float otherScale;
void Update ()
{
    other.Size = otherScale;
}
```

The Update () function in the MoreScope class attached to the Main Camera should look like the above code. Because the Size variable in the OtherScope class was made public, it's now accessible through the dot operator. When the scene is run, the size of the cube is controlled by the otherScale variable assigned to the Main Camera.

![](bbox=[0.17, 0.34, 0.83, 0.76])

You can click-drag on the otherScale variable that has been exposed to the Inspector panel with the Main Camera selected. This action directly affects the size of the cube in the scene. Even though there's no visible connection between the two objects, their variables have been connected to one another through a global connection.

Accessing a variable is not the only way a class can manipulate another class. Functions can also be accessed by another class, if they've been made public.

The importance here is that both MoreScope and OtherScope could see one another. Once they can see each other, the variables inside one another are accessible if they're made public. Could it be possible to declare variables that are accessible globally?