
In this case, pd is a new struct, where we make another version of playerData and copy the contents into pd. Therefore, if we make PlayerData pd2 and assign playerData to it, or even playerData, we'll have yet another copy of that same data in a new variable. Each variable pd, pd2, and playerData now all have unique duplicates of the data.

However, should we change struct to class, we'd have a different arrangement.

```csharp
public class PlayerData {
    public Vector3 Pos;
    public int hitPoints;
    public int Ammunition;
    public float RunSpeed;
    public float WalkSpeed;
}
```

The only change to the above code is changing struct to class. This is still a perfectly valid C# class and appears to be the same as a struct, but the similarities cease once a variable is assigned. The differences can be seen in the following simple example. Start by looking at the ClassVsStruct project and open the ClassVsStruct.cs component attached to the Main Camera.

```csharp
using UnityEngine;
using System.Collections;
public class StructVsClass : MonoBehaviour {
    struct MyStruct {
        public int a;
    }
    class MyClass {
        public int a;
    }
    //Use this for initialization
    void Start () {
        MyClass mClass = new MyClass();
        MyStruct mStruct = new MyStruct();
        mClass.a = 1;
        mStruct.a = 1;
        MyStruct ms = mStruct;
        ms.a = 3;
        Debug.Log(ms.a + " and " + mStruct.a);
        MyClass mc = mClass;
        mc.a = 3;
        Debug.Log(mc.a + " and " + mClass.a);
    }
}
```

In the above code, we have a struct called MyStruct and a class called MyClass. Both have a public field called int a, once in Start () function a new MyClass() and a new MyStruct() are created. As soon as these classes are created, we assign 1 to the .a fields in both the struct and the class.

After this, we have an interesting change. Using the MyStruct ms = mStruct, we create a copy of the MyStruct from mStruct and assign that copy to ms. Doing the same thing to MyClass mc, we assign mClass to mc. If we check the value of ms.a and mStruct.a, we get 3 and 1, respectively.

Doing the same thing to mc.a and mClass.a, we get 3 and 3, respectively. How did this happen and why is mc.a changing the value of mClass.a? When a class is assigned to a variable, only a reference to the class is assigned. A new copy is not made and assigned to the variable mc.

In the statement MyClass mc = mClass, we assign mc a reference to mClass. This contrasts to MyStruct ms = mStruct, where ms gets a copy of the value stored in mStruct. After a struct is assigned, it becomes an independent copy of the struct that was assigned to it. In order to break the reference, we cannot use mc = mClass, otherwise a reference will be created.

```csharp
MyClass mc2 = new MyClass();
mc2.a = mClass.a;
mc2.a = 7;
Debug.Log(mc.a + " and " + mClass.a + " and " + mc2.a);
```

By making a new instance of MyClass called mc2, we can assign the value from mClass.a to mc2.a, which will avoid a reference from being created between mc2 and mClass. The above code prints out the following output:

3 and 3 and 7

Even though we assigned the .a field of mc2 to mClass.a, we lose the reference between mc2 and mClass. When we change mc2.a to 7, it has no effect on mc.a and mClass.a. The differences between the struct and the class is subtle but distinct.

The values of structs are copied when assigned in the ms = mStruct fashion. To accomplish the same behavior with a class, we need to assign each field separately with mc2.a = mClass.a;. Only in this fashion can we actually make a copy of the value to mc2.a from mClass.a, not a reference.

### 6.8.3 Without Structs

The alternative to the struct type is to use another form of data containment like the array. Each object in the array can hold a different data type, but it must be addressed by its index number in the array. It would be up to you to remember if the walk speed was at index 4 or 3 in the array. Organizational issues make this far too easy to mess up and forget which index holds what data.

Once you start adding new types of data to this method of record keeping, chances are you'll forget something and your code will break. There are languages out there that don't have structs, and this is the only way to manage collection of data types. Be thankful for structs.

```csharp
public object[] PlayerDataArray;
//Use this for initialization
void Start ()
{
    PlayerDataArray[0] = new Vector3(); //position
    PlayerDataArray[1] = 10; //hit points
    PlayerDataArray[2] = 13; //ammo
    PlayerDataArray[3] = 6.5f; //run speed
    PlayerDataArray[4] = 1.2f; //walk speed
}
```

When another creature comes into contact with the player, it should be given a copy of the entire PlayerDataArray stored in playerData. This confines all of the data into a single object and reduces the need for making separate operations to carry over different data. To do the same to a class, we'd have to use the same idea of copying each parameter one at a time because of the earlier-mentioned behavior between a class and struct assignment.

### 6.8.4 Handling Structs

We'll start with the Structs project in Unity 3D. In this project, we have a scene with a box and an attached Struct.cs component. Structs are best used to contain a collection of data for a particular object. If we wanted to make a simple set of parameters for a box, we might use the following struct:

```csharp
struct BoxParameters
{
    public float width;
    public float height;
    public float depth;
    public Color color;
}
//put the new struct to use and name it myParameters
BoxParameters myParameters;
```

With this added to a new class attached to a box in the scene in Unity 3D, we have a system of storing and moving a collection of data using a single object. Within this object, we've assigned public variables for width, height, depth, and color.

To make use of this, we can adjust each one of the parameters individually within the structure using the dot operator.

```csharp
//Use this for initialization
void Start ()
{
    myParameters.width = 2;
    myParameters.height = 3;
    myParameters.depth = 4;
    myParameters.color = new Color(1,0,0,1);
}
```

In the Start () function, we can access the myParameters variables and assign them values. Once there are usable values assigned to the BoxParameters myParameters, we can use them as a variable passed to a function.

```csharp
void UpdateCube(BoxParameters box)
{
    Vector3 size = new Vector3(box.width, box.height, box.depth);
    gameObject.transform.localScale = size;
    gameObject.renderer.material.color = box.color;
}
```

The new function can access the BoxParameters passed to it using the same dot accessor and expose values that were assigned to it; the dot is an operator, and not exclusive to just accessors, but properties, functions, and all struct and class members. The first statement creates a new Vector3 size. The size is then assigned a new Vector3(), where we extract the width, height, and depth and assign those values to the Vector3's x, y, and z parameters.

Once the Vector3 is created, we assign the values to the gameObject.transform.localScale. After this, we're also able to change the gameObject material's color by assigning the renderer.material.color to box.color from the BoxParameters values.

To put these two things together, we can make some interesting manipulations in the gameObject's Update () function.

```csharp
void Update ()
{
    float h = (100 * Mathf.Sin(Time.fixedTime))/10;
    myParameters.height = h;
    UpdateCube(myParameters);
}
```

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_347_0.png)

Now we've got a stretching cube. By grouping variables together, we've reduced the number of parameters we need to pass to a function or even the number of functions we would have to use to accomplish the same task.

### 6.8.5 Accessing Structs

If a structure is limited to the class where it was created, then it becomes less useful to other classes that might need to see it. By creating another class to control the camera, we can better understand why other classes need access to the cube's BoxParameters.

By moving the struct outside of the class, we break out of the encapsulation of the classes.

```csharp
using UnityEngine;
using System.Collections;
//living out in the open
public struct BoxParameters
{
    public float width;
    public float height;
    public float depth;
    public Color color;
}
public class Struct : MonoBehaviour
{
    public BoxParameters myParameters;
    //Use this for initialization
    void Start () {
    myParameters.width = 2;
    myParameters.height = 3;
    myParameters.depth = 4;
    myParameters.color = new Color(1,0,0,1);
    }
    void UpdateCube(BoxParameters box)
    {
    Vector3 size = new Vector3(box.width, box.height, box.depth);
    gameObject.transform.localScale = size;
    gameObject.renderer.material.color = box.color;
    }
}
```
