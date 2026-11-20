```
}
//Update is called once per frame
void Update ()
{
    float h = (100 * Mathf.Sin(Time.fixedTime))/10;
    myParameters.height = h;
    UpdateCube(myParameters);
}
}
```

From the above completed code of the Struct class, we can see that the struct has been moved outside of the class declaration. This changes the BoxParameters into a globally accessible struct.

```
//living out in the open
public struct BoxParameters
{
    public float width;
    public float height;
    public float depth;
    public Color color;
}
```

When a class is made, its contents are encapsulated within curly braces. The variables or functions created inside of the class contents are members of that class. Should any new enum or struct be moved outside of that class, it becomes a globally declared object.

Create a new class called UseStruct.cs and add it to the Main Camera in the scene.

```
using UnityEngine;
using System.Collections;
public class UseStruct : MonoBehaviour
{
    BoxParameters ThatBox;
    //uses globally accessible BoxParameters struct!
    //Use this for initialization
    void Start ()
    {
    }
    //Update is called once per frame
    void Update ()
    {
        ThatBox =
        GameObject.Find("Cube").GetComponent<Struct>().myParameters;
        gameObject.transform.position =
        new Vector3(0,ThatBox.height*0.5f, -10);
    }
}
```

The new class can see the BoxParameters struct because it's not confined within the Struct.cs class. The myParameters should be made public so it can be accessed outside of the Struct class. We can then assign UseStruct's ThatBox struct the Cube's Struct.myParameters. Through some clever use of ThatBox.height, we can make the camera follow the resizing of the Cube in the scene with the following statement:

```
gameObject.transform.position = new Vector3(0, ThatBox.height*0.5f, -10);
```

# 6.8.6 Global Access

In practice, it's a good idea to have a more central location for your globally accessible structs and enums. A third class in the project called Globals.cs can contain the following code: