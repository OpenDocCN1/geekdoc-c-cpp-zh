Download the project from the website https://github.com/badkangaroo/UnityProjects/archive/master.zip and open the LogicScene. Open the Logic.cs found in the Project panel that has been attached to a cube found in the game hierarchy. MonoDevelop should launch. A few public variables have been created and should already have A_Cube, B_Cube, and C_Cube assigned in the scene. If not, then it's easy to drag and drop the objects into their slots in the Unity Editor's Attribute Editor panel.

Now, let's focus on the Update () loop, to add some behavior to our little cube friend. A quick search on Google for "Unity change material color" reveals renderer.material.color = Color.red. To see if this function works, we'll add it to our first Update () ;

```
void Update () {
    renderer.material.color = Color.red;
}
```

Sure enough, our cube changes to a red color when the game is started. Okay, so we know this function does what we need it to.

```
void Update () {
    Color col = Color.red;
    renderer.material.color = col;
}
```

To have a visible change in the game while it's playing we need to change the color assignment into a variable. However, in this example, we've set it once dynamically when it was declared. Checking again in the game confirms that this works just as well.

```
public GameObject A_Cube;
public GameObject B_Cube;

void Update () {
    Color col = Color.red;
    float Ax = A_Cube.transform.position.x;
    float Ay = A_Cube.transform.position.y;
    float Bx = B_Cube.transform.position.x;
    float By = B_Cube.transform.position.y;
    renderer.material.color = col;
}
```

Next, we're going to want to collect some data from the scene from the other cubes placed in the world. We've added an A_Cube and a B_Cube to the class. To assign these, create a couple more cubes in the scene and drag them from the hierarchy into the slots in the Inspector panel.

![](bbox=[0.15, 0.7, 0.85, 0.93])