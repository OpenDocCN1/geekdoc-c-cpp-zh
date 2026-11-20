When this code is run, we get the following result. We have a simple dialog with Cube and Main Camera listed, quite simple.

![](bbox=[0.246, 0.14, 0.765, 0.408])

Where this becomes more interesting is when we add some code to the Cube, which affects the list of items. Attached to the cube is a class called Problem.cs that stomps on the list of items. The Problem.cs classes uses the Start () function to assign the variable MyText string found in Game.cs. This function is affecting a variable unrelated to the Problem.cs class; this is a side effect.

```
using UnityEngine;
using System.Collections;
public class Problem : MonoBehaviour
{
    //Use this for initialization
    void Start ()
    {
        Game.MyText = "nope.";
    }
}
```

With the above code, our nice dialog is denied:

![](bbox=[0.281, 0.685, 0.719, 0.94])