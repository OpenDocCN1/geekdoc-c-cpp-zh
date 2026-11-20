
zombies, we'll need to assign them some specific zombie behaviors. Therefore, we might create a new ZombieData.cs class that could include some zombie information.

```
using UnityEngine;
using System.Collections;
public class ZombieData : MonoBehaviour
{
    public int hitpoints;
}
```

Here's a very simple zombie class that has nothing more than some hitpoints. I'll leave the rest up to your game design to fill in. Then, in a new Example.cs script, I've added in some logic to create a bunch of game objects. Some of them have ZombieData; some don't.

```
using UnityEngine;
using System.Collections;
public class Example : MonoBehaviour
{
    public GameObject[] gos;
    //Use this for initialization
    void Start ()
    {
        gos = new GameObject[10];
        for (int i = 0; i < 10; i++)
        {
            GameObject go = GameObject.CreatePrimitive(PrimitiveType.Cube);
            Vector3 v = new Vector3();
            v.x = Random.Range(-10, 10);
            v.z = Random.Range(-10, 10);
            go.transform.position = v;
            go.name = i.ToString();
            if (i % 2 == 0)
            go.AddComponent (typeof(ZombieData));
        }
        gos[i] = go;
    }
    //Update is called once per frame
    void Update ()
    {
    }
}
```

The for loop in Start() takes 10 new game objects temporarily stored as go. This is done with GameObject go = GameObject.CreatePrimitive(PrimitiveType.Cube); we're creating 10 cube primitives. Then, we create a new Vector3(), with Vector3 v = new Vector3(); Once v is created, we give x and z a new value between -10 and 10 using Random.Range(-10,10); and then assign the v to the new game object go with go.transform.position = v. For clarity, we give each go a new name after its iteration number from the for loop using go.name = i.ToString();. Once the new game object go is created, we assign it to an array at the class level called gos. Then, we get to if (i % 2 == 0) { go.AddComponent (typeof (ZombieData)); }, which assigns a new ZombieData object to each go if i % 2 is 0. The i % 2 is a clever way to check if a number is even or odd. Therefore, in this case, if the number is even, then we assign a new ZombieData; otherwise, no ZombieData is assigned. This means half of the cubes are not zombies.

## 5.10.3 Foreach—Again

In a normal game setting, you might have many different types of objects in a scene. Some objects might be zombies, whereas others might be innocent humans running away from the zombies. We're creating a number of game objects to simulate a more normal game setting.

```
//Update is called once per frame
void Update ()
{
    foreach (GameObject go in gos)
    {
        ZombieData zd =
        (ZombieData)go.GetComponent (typeof (ZombieData));
        if (zd == null)
        {
            continue;
        }
        if (zd.hitpoints > 0)
        {
            break;
        }
        print (go.name);
        zd.hitpoints = 10;
    }
}
```

Now, just for the sake of using both continue and break in some logical fashion, we use the array to check through our list of game objects using foreach(GameObject go in gos). The first line, ZombieData zd = (ZombieData)go.GetComponent(typeof (ZombieData)); assigns a ZombieData to the variable zd. The next line does something interesting.

Here, null is useful, in this case, if the object in the array has no ZombieData, then zd will not be assigned anything. When zd is not assigned anything, its data remains null. Therefore, in this case, if there's no zombie data assigned to the object in the array, we're looking at then continue, or in this case, go back to the top of the loop, and move on to the next item in the array. Continue means stay in the loop but skip to the next item.

If zd exists, then we move to the next line down and we don't hit continue. Therefore, we can check if zd.hitpoints is greater than 0; if it is, then we'll stop the loop altogether. Otherwise, we'll go and print out the game object's name and then assign 10 hitpoints.

The result of this loop prints out the even-numbered named game objects, and assigns them 10 hitpoints, but it does this printout and assignment only once. If a zombie's hitpoints were to fall below 0, then the zombie's name would be printed out and his hitpoints would be reassigned to 10.

For an AI character, it would be useful to know what objects in the scene are zombies. And your zombies should know what objects in the scenes are players. In your zombie behavior code, you might use something like the following.

```
if (playerController == null) {
    continue;
}
```

This code is used to skip on to the next object in the scene, which might be a player. Likewise, you could do the following with null.

```
if (playerController != null) {
    attackPlayer();
}
```

This statement would be just as useful. Likewise, you can do things before using continue. If your zombie needed a list of characters in the scene, you would want to add them to an Array List, which is different from an Array and you would want to add them to an array first.

```
HumanData hd = (HumanData)go.GetComponent (typeof(HumanData));
if (hd != null) {
    allHumans.Add(go);
    continue;
}
```

In the above example, we'd check the go if it's got a HumanData component. If it does, add it to an array list called allHumans, and then continue to the next object in the list.

## 5.10.4 What We've Learned

The previous section was a simple use of break and continue. As more complex situations arise, then using the Jump Statements comes in handy. The jump statements are often used while searching through an array of many different kinds of objects.

When reading through other people's code, it's often useful to do a search for various keywords when you're interested in seeing how they are used. By searching for continue; or break;, you might find several different uses that might have not come to your mind immediately.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_256_0.png)

If you've downloaded some code assets from the Asset Store, you can use the following path to sort through their code base to find various places where more unique keywords are used: Search → Find in Files. Much about what is covered in this book is to introduce minimal uses for various features of the C# language.

Discovering the many different ways code can be used comes with experience, and it's something that cannot be taught in a single volume of text. The process of learning different programming features is like looking at a tool box and knowing what a screw driver looks like. It's an entirely different process to understand how it's best used.

## 5.11 Multidimensional Arrays

```
int[,] TwoDimensionalArray;
```

An array is a single list of objects. Each entry is identified in the array by an index. By adding an additional index, we're allowed to create an additional depth to the array. When working with a single-dimensional array, we can get very simple attributes about the contents of that array.

```
void Start () {
    GameObject[] oneDimension = new GameObject[5];
    for(int i = 0; i < oneDimension.Length; i++) {
        Debug.Log(i);
    }
}
```

With the above statement, we get an output, showing us 0 to 4 printed to the Console panel in Unity 3D. Using `oneDimension.Length`, we get a value representing the number of items in the array. At the moment, though, we have not added anything to the contents of each index. This situation is altered with the following change to the array's declaration.

```
GameObject[,] twoDimension = new GameObject[2, 3];
for(int i = 0; i < twoDimension.Length; i++) {
	Debug.Log(i);
}
```

With the above statement, we get 0 to 5 printed to the Console panel in Unity 3D. The `Array.Length` parameter simply returns the total number of items in the array, but we're not able to get any specific information on how the indices are arranged. To get a better feel for the contents of the array, we might consider the TwoDimensionalArray as a grid of two columns by three rows.

### 5.11.1 Columns and Rows

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_257_0.png)

As shown in the above image, we have a 2 by 3 grid as a representation of the `GameObject[2, 3]` array. Each box holds onto a `GameObject`. A multi dimensional array has its place in programming, though it is rare, and the coding is usually better handled using a couple of single-dimensional arrays. However, it's more convenient to pass a single multi dimensional array to a function than it is to pass two single-dimensional arrays.

To utilize this array, we'll want to populate the array with some `GameObject`s.

### 5.11.1.1 A Basic Example

Let's begin with the MultiDimensionalArray project in Unity 3D and open the scene.

```
void Start ()
{
	GameObject a = new GameObject ("A");
	GameObject b = new GameObject ("B");
	GameObject c = new GameObject ("C");
	GameObject d = new GameObject ("D");
	GameObject e = new GameObject ("E");
	GameObject f = new GameObject ("F");
	GameObject[,] twoDimension =
		new GameObject[2, 3]{{a, b, c}, {d, e, f}};
}
