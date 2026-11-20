We now have x and y coordinates from both A_Cube and B_Cube. Now, to create a simple placement puzzle, we can use a bit of logic to manipulate the color of the cube. We're going to check the x coordinate of A against the x coordinate of B. When Ax is greater than Bx, we're going to change the color of the cube from black to blue.

```
public GameObject A_Cube;
public GameObject B_Cube;
void Update ()
{
    Color col = Color.red;
    float Ax = A_Cube.transform.position.x;
    float Ay = A_Cube.transform.position.y;
    float Bx = B_Cube.transform.position.x;
    float By = B_Cube.transform.position.y;
    if (Ax > Bx) {
        col = Color.black;
    } else if (Ax < Bx) {
        col = Color.blue;
    }
    renderer.material.color = col;
}
```

To see this code in action, go to the Scene panel, select either the A or the B cube, and move it around following the x or red arrow.

![](bbox=[0.22, 0.46, 0.78, 0.65])

Now moving around either the A_Cube or the B_Cube around on the x will switch the color of the cube from blue to black. The placement of the if statement is important. The order in which if statements appear in the code has a direct effect on the final color of the material we're setting. Focus on the first if statement.

```
if (Ax > Bx) {
    float d = Ax + Bx;
    if (d > 5.0f) {
        col = Color.yellow;
    }
    col = Color.black;
} else if (Ax < Bx) {
    col = Color.blue;
}
```

In the first statement in the code below, we set col = Color.black, before the if (d > 5.0f) statement. If the distance between Ax and Bx is greater than 5, we set the color to yellow. However, in this example, nothing happens.