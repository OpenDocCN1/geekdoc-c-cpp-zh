# 7.19.1. A Basic Example

This example starts with the Dictionaries project. Open the scene and we'll have a Main Camera with a Dictionaries component attached.

```
using UnityEngine;
using System.Collections;
//new directive for dictionaries
using System.Collections.Generic;
public class Dictionaries : MonoBehaviour
{
//declare a new dictionary called MyDictionary
Dictionary<string, int> MyDictionary;
//Use this for initialization
void Start ()
{
MyDictionary = new Dictionary<string,int>();
MyDictionary.Add("Zombies",10);
//prints 10
Debug.Log (MyDictionary["Zombies"]);
}
}
```

We need to add a new directive named Systems.Collections.Generic that has the Dictionary data type in it. We can use it any number of ways, but one of the most common is the Dictionary<string,int> combination. This allows us to use a string to find a value in the dictionary.

The structure of the declaration of a Dictionary is < first type, second type >, where the first type you use is called a key and the second type is the value that is associated with that key. The key, or the first value, must all be unique throughout the dictionary.

```
MyDictionary = new Dictionary<string,int>();
MyDictionary.Add("Zombies",10);
MyDictionary.Add("Zombies", 7);
```

If we try to use the above code, we'll get the following error:

> ArgumentException: An element with the same key already exists in the dictionary.

When a dictionary is used, the key is the value that is used to find the association to the second type. Therefore, in the above code, if you asked for "Zombies" the dictionary would not be able to tell you 10 or 7.

To add dictionary entries to the dictionary, we use the MyDictionary.Add("Zombies",10); to push strings with associated values into the variable. To retrieve them, we use what looks like addressing to an array.

```
MyDictionary = new Dictionary<string,int>();
MyDictionary.Add("Zombies",10);
Debug.Log (MyDictionary ["Zombies"]);
```

MyDictionary ["Zombies"] acts as though it were the value assigned when using the .Add() statement. We can use different types in the dictionary as well.

```
Dictionary<int, Object> obs = new Dictionary<int, Object>();
Object[] allObjects = GameObject.FindObjectsOfType(typeof(Object)) as
Object[];
for(int i = 0; i < allObjects.Length; i++) {
```