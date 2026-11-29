
![](img/1505e1cd164d9e83b2232566fbbd627b_120_0.png)

Figure 3-10: Deactivating the collider for the launcher

Next, we will create the actual projectile that will consist of a simple sphere. This sphere will be used as a template for any projectile fired from the launcher.

- Create a new sphere (Game Object | 3D Object | Sphere).
- Rename it ball.
- Change its scale settings to (0.2, 0.2, 0.2) so that its radius is .2.

Because this ball will be used as an airborne projectile, it will need to behave as if it was subject to gravity and emulate other physics-based behaviors. For this, we can add what is called a rigid body to this object; this is a component that effectively gives physics properties to an object:

- Select the object labeled ball.
- From the main menu, select: Component | Physics | Rigidbody.
- You should now see in the Inspector that a component called Rigidbody has been added to the object called ball, as described on the next figures.

![](img/1505e1cd164d9e83b2232566fbbd627b_121_0.png)

Figure 3-11: Adding a Rigidbody component

![](img/1505e1cd164d9e83b2232566fbbd627b_121_1.png)

Figure 3-12: Checking the ball's physics properties

From the previous figure, we can see that this object will have a mass of 1 kilogram and that it will be subject to gravity.

Once this is done (i.e., once you have added the Rigidbody component), we can now create a prefab with this particular object.

The idea of a prefab is that sometimes you would like to instantiate or create objects based on a template. So, a prefab can be used as a template and then instantiated when needed.

In our case, we want to create several projectiles, so we will create a prefab that can be used for every projectile.

- In the Project window, select the folder called Assets.
- Then select the option Create | Folder as described on the next figure.

![](img/1505e1cd164d9e83b2232566fbbd627b_122_0.png)

Figure 3-13: Creating a new folder

- This will create a new folder. Rename this folder launcher and double-click on it, so that the next asset (i.e., the new prefab) that we create is saved in this folder.
- In the Project window, select Create | Prefab, this will create a prefab symbolized by a grey cube in the Project window (or the folder that was selected before your created your prefab).
- Rename this prefab projectile.

![](img/1505e1cd164d9e83b2232566fbbd627b_122_1.png)

Figure 3-14: Adding a prefab

- Drag and drop the object called ball (from the Hierarchy window) on this prefab; you may notice that the prefab has turned to blue; which means that it now contains an object that can be instantiated (as illustrated on the next figure).

![](img/1505e1cd164d9e83b2232566fbbd627b_123_0.png)

Figure 3-15: Creating a new prefab

Once the prefab has been created, it is time to create a script that will control the launcher and instantiate projectiles.

- From the **Project** window, create a new C# script (**Create | C# Script**) named **LaunchProjectile**.

- Once it has been created, please open this script in your code editor.

The first thing we will do in this script, is to create a member variable that will act as a placeholder for the projectile. So we will create a **public** variable for the projectile's prefab, so that, when the script has been attached to an object, we can drag and drop the prefab to this empty field.

- Please add the following code to the script, within the class definition (new code in bold).

```csharp
using UnityEngine;
using System.Collections;

public class LaunchProjectile : MonoBehaviour
{
    public GameObject projectile;
    // Use this for initialization
    void Start () {

    }

    // Update is called once per frame
    void Update () {

    }
}
```

Then, we can try to detect when the player has pressed a key on the keyboard so that an object (i.e. a projectile) can be instantiated in this case. Please enter the following code within the **Update** function.

```csharp
void Update ()
{
    if (Input.GetKeyDown (KeyCode.P))
    {
        GameObject t = (GameObject) Instantiate (projectile,
        transform.position, Quaternion.identity);
    }
}
```

In the previous code:

- We check whether the key **P** has been pressed.
- We then create a new **GameObject** using the keyword **Instantiate**. This **GameObject** is created (or instantiated) from the **projectile** prefab; its position will be the same as the object linked to this script (i.e., in our case, this will be the launcher, using **transform.position**), and no rotation will be applied to this new object.
- We also add the keyword **GameObject** before the keyword **Instantiate**; this is to ensure that the object created is of type **GameObject**. In programming terms, it is called **casting**.

About casting: as you will be coding in C#, the compiler will require that every time you create or initialize a variable, that the type of the left side of the equal sign is the same as the type on the right side of the equal sign. Using casting can help to ensure that this condition is fulfilled. If you omit to perform this casting, Unity may throw an error that may look like “Cannot implicitly convert type”. So if you ever get this error message, you may check the types of the variables on either sides of an equal sign and use casting, if need be.

- We can now save our script.

- After checking that it includes no errors, we can then drag and drop it on the object called launcher in the Hierarchy window.

There is now one last thing we need to do; that is, dragging and dropping the prefab we have created initially on to the field called projectile in the script that is attached to the launcher.

- Please select the object launcher in the Hierarchy window.

- In the Inspector window, you should see that there is an empty field, in the component LaunchProjectile, called projectile.

![](img/1505e1cd164d9e83b2232566fbbd627b_125_0.png)

Figure 3-16: Checking the script LaunchProjectile

- Please drag and drop the projectile prefab from the Project window to this field; this will effectively set the value of the variable projectile in the script to the prefab, as described on the next figure.

![](img/1505e1cd164d9e83b2232566fbbd627b_125_1.png)

Figure 3-17: Setting a public variable with a prefab

Note that we can access this variable because it was previously set as **public** in our script.

Once this is done, let's play the scene and test our script.

- Please play the scene.
- Move the character near the launcher.
- Press the **P** key, and you should notice that balls are dropped from the launcher, as described on the next figure.

![](img/1505e1cd164d9e83b2232566fbbd627b_126_0.png)

Figure 3-18: Testing the launcher

So at this stage, the instantiation is working properly; however, we would like now to add a force to these spheres, so that they are effectively propelled in the air (rather than being dropped on the ground). Before that, there is also another aspect that we need to look at: as we create these projectiles, they may start to overcrowd the scene and we could decide to destroy them after a few seconds, to keep performances high. For this purpose, we will use the method **Destroy**.

- Please add the following code, within the code that tests for the user input (just after the instantiation; the new code is highlighted in bold).

```csharp
void Update ()
{
    if (Input.GetKeyDown (KeyCode.P))
    {
        GameObject t = (GameObject) Instantiate (projectile,
        transform.position, Quaternion.identity);
        Destroy (t,3);
    }
}
```

In the previous code, we destroy the ball that has been instantiated after three seconds.

- Please save your code.
- Play the scene.
- Move the character near the launcher.
- Press the P key several times.
- Check that the balls that have been created disappear after a few seconds.

We can now start to think about adding a force to the projectiles. To do so, we will be using a method that exists for all rigid bodies, called AddForce. This method will add a force to a specific rigid body, based on a direction and a magnitude (i.e., intensity).

- Please add the following code just after the Destroy statement that we have added earlier.

```csharp
t.GetComponent<Rigidbody>().AddForce(transform.forward * 500);
```

In the previous code:

- We access the Rigidbody component of our object.
- We then add a force forward with an intensity of 500.

Now, the last modification we will make will be to ensure that the launcher is always facing the player, so that the projectile is launched towards the player. Thankfully, Unity provides a method that makes it possible to look at (or rotate to face) a particular object; this method usually needs a target to look at; in our case this will be the player. So let's create this feature.

- Please add the following code at the beginning of the class.

```csharp
public GameObject target;
```

- This variable will be used as a placeholder so that the player becomes the target for this launcher.
- Then, we can add the following line within the code that tests for the user input.
