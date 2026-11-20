```
{
    get{return this.number;}
    set(this.number = value;}
}
public MyAttribute(string name)
{
    this.name = name;
}
}
```

We have a field for a name and a number as well as a constructor that sets the name. Most important is the [AttributeUsage(AttributeTargets.All)] attribute applied to the class that is inheriting from Attribute. This might seem a bit redundant, but it's all necessary.

First, we're inheriting from the Attribute base class. This class contains many different functions, which we'll be using in a moment. In the MyAttribute class, we get to add any information which we might want to use later on. In this case, we're going to look for a name and number.

The last is an attribute applied to the MyAttribute class. Inside the square brackets [], we have the AttributeUsage() function with AttributeTags.All enum in the argument list. This indicates that the attribute can be applied to any type of data. We'll see how this can be modified later on.

# 8.11.4 Attribute Constructor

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
```