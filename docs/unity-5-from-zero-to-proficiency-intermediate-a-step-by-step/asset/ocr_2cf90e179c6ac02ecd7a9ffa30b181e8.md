# # CREATING A WEAPON

So, well done: at this stage we can cast rays and detect the object in front of the player. So the next step for us is to create and fire a weapon, and detect, using the ray cast, whether and where the bullet has hit a target. In this case, we will instantiate particles at the exact point of impact. So let's open the script **ManageWeapons**.

First, we will define a placeholder (i.e., a **public** variable accessible from the **Inspector**) that holds the particles to be used at the point of impact (i.e., at the intersection between the ray and the object in front of the player).

+   - Please modify the code to declare a new **GameObject** as follows (new code in bold).

```
```csharp
public class ManageWeapons : MonoBehaviour
{
    Camera playersCamera;
    Ray rayFromPlayer;
    RaycastHit hit;
    public GameObject sparksAtImpact;
}
```
```

+   - We will then make sure that the ray is casted only when a specific key has been pressed, by adding the following code to the **Update** method (new code highlighted in bold).

```
```csharp
Debug.DrawRay(rayFromPlayer.origin, rayFromPlayer.direction * 100, Color.red);
if (Input.GetKeyDown(KeyCode.F))
{
    if (Physics.Raycast(rayFromPlayer, out hit, 100))
    {
        print("The object " + hit.collider.gameObject.name + " is in front of the player");
        Vector3 positionOfImpact;
        positionOfImpact = hit.point;
        Instantiate(sparksAtImpact, positionOfImpact, Quaternion.identity);
    }
}
```
```

In the previous code,

+   - We check that the key **F** has been pressed (you could have chosen any other key also) before ray casting.

+   - We then create a new **Vector3** variable called **positionOfImpact** that is used to store the position of the impact (i.e., this is the intersection between the ray and the object in front of the player).