
{
    get { return this.number; }
    set { this.number = value; }
}
public MyAttribute(string name)
{
    this.name = name;
}
}

We have a field for a name and a number as well as a constructor that sets the name. Most important is the [AttributeUsage(AttributeTargets.All)] attribute applied to the class that is inheriting from Attribute. This might seem a bit redundant, but it's all necessary.

First, we're inheriting from the Attribute base class. This class contains many different functions, which we'll be using in a moment. In the MyAttribute class, we get to add any information which we might want to use later on. In this case, we're going to look for a name and number.

The last is an attribute applied to the MyAttribute class. Inside the square brackets [], we have the AttributeUsage() function with AttributeTargets.All enum in the argument list. This indicates that the attribute can be applied to any type of data. We'll see how this can be modified later on.

## 8.11.4 Attribute Constructor

The MyAttribute class has a public MyAttribute() constructor. This constructor accepts a string name that is then assigned to this.name. The attribute's constructor is important when using an attribute as it's fulfilling the various attribute properties that can be seen when reflection.

For the MyAttribute to be assigned to a class member and have some information, it needs a constructor, which adds any data inside the attribute that will be needed later on. Assigning multiple arguments to the constructor allows for more than one property of the attribute to be assigned.

Once we've got a useable constructor, we're ready to use the attribute. To see the attribute in Unity 3D, open the SpecialAttributes.cs file in the project, and we'll be seeing the following code:

```
using System;
using UnityEngine;
using System.Collections;
using System.Reflection;
public class SpecialAttributes : MonoBehaviour
{
    [Serializable]
    public class nestedClass
    {
        public int myInt;
        [MyAttribute("So Special.")]
        public int SpecialInt;
    }
}
public nestedClass MyNestedClass;
[NonSerialized]
public int PlainOldInt;
void Start ()
{
    MemberInfo[] memberInfos = typeof(nestedClass).GetMembers();
    foreach(MemberInfo info in memberInfos)
    {
        Debug.Log(info);
        object[] myAttrib = info.GetCustomAttributes(true);
        foreach(MyAttribute ma in myAttrib)
        {
            Debug.Log(ma.Name);
        }
    }
}
}
```

In the SpecialAttributes class, we create a new nestedClass{} where we have a regular public int myInt;, followed by a more special public int SpecialInt; that has the [MyAttribute("Special Int.")] assigned to it.

Here, we have extended Start () function with some reflection tests to get each member from the nestedClass. To do this, we used the typeof (nestedClass).GetMembers () that returns an array of MemberInfo objects. On each information in the memberInfos array, we need to scan for each custom attribute using the info.GetCustomAttributes () . The bool true in the GetCustomAttributes () argument list tells the function to check any inherited classes for attributes as well. It's also important to see how we're using MyAttribute ma in the foreach statement. The object[] myAttrib is an array of type object and not MyAttribute. When the MyAttribute ma is used against an array of a different type, it's automatically cast to the MyAttribute type. Only if the cast succeeds, then the contents of the foreach loop are executed.

## 8.11.5 Multiple Attributes

Each custom attribute should be fairly specific. The special instructions or hint which you mark a field or function with should be for a specific use. If you need to add multiple attributes to a class member, then you can stack them.

```
[AttributeUsage(AttributeTargets.All, AllowMultiple = true, Inherited = true)]
```

The addition of AllowMultiple = true tells the attribute that you can stack different attributes over a class member. In addition, we can add the Inherited = true option to this attribute as well. This code tells anything inspecting this attribute that any child class inheriting the member will also have the accompanying attribute.

```
[SpecialAttribute]
[SuperficialAttribute]
public int myInt;
```

or

```
[SpecialAttribute, SuperficialAttribute]
public int myInt;
```

The myInt in the above example will have an array of attributes associated with it. So in the case with the code we just used, object[] myAttrib will have two different attributes associated with it.

```
foreach (MemberInfo info in memberInfos)
{
    object[] myAttribs = info.GetCustomAttributes(true);
    foreach(Attribute attrib in myAttribs)
    {
        if(attrib is MyAttribute)
        {
            MyAttribute ma = attrib as MyAttribute;
            Debug.Log("Found "
            + info.ToString()
            + " attrib is a "
            + ma.Name);
        }
    }
}
if(attrib is MyOtherAttribute)
{
    MyOtherAttribute ma = attrib as MyOtherAttribute;
    Debug.Log("Found "
    + info.ToString()
    + " attrib is a "
    + ma.OtherName);
}
}
}
```

To make things a bit more simple, we can check the types of attributes and cast them as they are found. Once they have been cast, we can extract the expected information and make use of it. In this example, we're just looking at simple casts to find the attributes. Once the attribute is found, we have both the information from the attribute and the member of the class that the attribute is associated with.

## 8.11.6 Putting Attributes to Work

To make an attribute useful, we can make associations with some classes that aren't necessarily based on MonoBehaviour having an active Update () function. The MonoBehaviour base class makes them considerably more controllable. Starting with a simple class that isn't based on MonoBehaviour, we have something like the following:

```
using UnityEngine;
using System.Collections;
public class BaseClass
{
public string name;
public BaseClass(string n)
{
this.name = n;
}
public void OnUpdate ()
{
Debug.Log(name + " is updating...");
}
}
```

This gives us a fast, light class to start with. Then over the OnUpdate () function, we'll add an attribute called "Update." In this case, we'll give the attribute the name Update, which we'll look for when using the reflection system we had earlier. Inside of the new base class, we add the following attribute

```
[MyAttribute("Update")]
public void OnUpdate ()
{
Debug.Log(name + " is updating...");
}
```

The small fragment shows the MyAttribute added to the function. Now it's a matter of creating a few different instances of this in the scene. This provides a simple test that if there are many different objects in a scene, they can all share an attribute over different functions. We'll add that to our example in a moment.

```
void Start ()
{
    baseClasses = new BaseClass[10];
    for (int i = 0; i < 10 ; i ++)
    {
        BaseClass bc = new BaseClass(i.ToString());
        baseClasses[i] = bc;
    }
}
```

This will create a number of BaseClass objects and add them to an array. These objects can also be done with an ArrayList and using GameObject.FindObjectsOfType(typeof(object)); to get everything in the scene. After that, we would be able to sift through all of the objects, including all C# classes, and look for MyAttribute.

Next in the SpecialAttributes.cs class, we'll implement an Update () function as well as an event to get updated in the Update () loop.

```
public delegate void UpdateHandler();
public event UpdateHandler UpdateEvent;
void Update ()
{
    if(UpdateEvent != null)
    {
        UpdateEvent();
    }
}
```

This will create a handler and an event which is called inside of the Update () function called on each frame, thanks to MonoBehaviour. The BaseClass cannot do this on its own as it's not a child of MonoBehaviour. For this reason, we'll be using a UpdateEvent to call any function with the MyAttribute("Update") assigned.

Now the tricky part begins. We need to look at the class, find all the functions in the classes, get the attributes of those functions, and then add the function to the UpdateEvent. First we'll start with getting each object.

```
foreach(object o in baseClasses)
{
    Type t = o.GetType();
    MethodInfo[] methods = t.GetMethods();
}
```

The above code does two things: It looks into our array of found objects and then gets the type of the object with Type t = o.GetType(), so we can get the methods from t with the GetMethods() reflection function. This turns into a MethodInfo[] array. Once we have this array, we can sort through each one and look for attributes.

```
foreach(object o in baseClasses)
{
    Type t = o.GetType();
    MethodInfo[] methods = t.GetMethods();
    foreach(MethodInfo method in methods)
    {
        object[] attributes = method.GetCustomAttributes(true);
    }
}
```

To continue we'll look at the object's custom attributes assigned to the object[] attributes variable. So foreach method in method is how we'll look through the array MethodInfo[] obtained from
