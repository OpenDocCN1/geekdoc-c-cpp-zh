![](bbox=[0.123, 0.081, 0.849, 0.379])

Figure 4-71: The final layout

Now that we have defined the appearance and location of our buttons, we will write the necessary code to handle clicks (or taps) on these buttons.

Please create a new empty object called manageBt | Create
Create a new C# script called ManageBT (i.e., from the Project window, select: Create | C#
Drag and drop this script to the object
Open the script
Add the following code at the beginning of the script.

```
using UnityEngine.SceneManagement;
```

The previous code is necessary so that we can use the built-in function

Add the following code just before the end of the class:

```
public void StartGame()
```