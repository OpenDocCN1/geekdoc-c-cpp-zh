```
obs.Add(i, allObjects[i]);
Debug.Log(obs[i]);
}
```

The above code will print out every Object found in the scene. The specific line obs[i] is all it takes to extract an object found in the scene by using an int. To make this a bit more clear, we can use the following three statements:

```
Debug.Log(obs[1]);
Debug.Log(obs[2]);
Debug.Log(obs[3]);
```

This code produces the following three messages in the Console panel:

```
Main Camera (UnityEngine.AudioListener)
UnityEngine.Debug:Log(Object)
MyDictionary.Start () (at Assets/MyDictionary.cs:19)
Main Camera (UnityEngine.FlareLayer)
UnityEngine.Debug:Log(Object)
MyDictionary.Start () (at Assets/MyDictionary.cs:20)
Main Camera (UnityEngine.GUILayer)
UnityEngine.Debug:Log(Object)
MyDictionary.Start () (at Assets/MyDictionary.cs:21)
```

Therefore, obs[1] is the Main Camera's AudioListener, which itself isn't so important as how we are currently referencing it. The dictionary obs is now array, to which we use an int. At each entry in the dictionary, we have an associated object.

Dictionaries use generics to help make any combination of types to map from one type to another, not just referencing objects by a number. These can be used for any number of data systems. Usually, when addressing a large number of similar applications, we can use dictionaries to a great degree.

Scoreboards can be kept in a simple dictionary. Dictionary<string,int> can be used to associate player name with score. However, the advantage here is the number of built-in fail-safes that the Dictionary class comes with.

With this sort of data structure, we're allowed to ask how many zombies there are in the scene, with int numZombies = MyDictionary["zombies"]. Using a dictionary in this way adds a simple interface for storing an arbitrary number of values and things in the scene.

# 7.19.2 ContainsKey

To put this Dictionary to some use, we'll add in some code to give us the names of the objects in a scene.

```
//lists GameObject names in the scene
Dictionary<string, int> SceneDictionary = new Dictionary<string, int>();
//get all of the objects in the scene
GameObject[] gos = GameObject.FindObjectsOfType(typeof(GameObject)) as
GameObject[];
//iterate through them and add them to the dictionary
foreach (GameObject go in gos)
{
    //check if we've already found an object with the GameObject's name
    bool containsKey = SceneDictionary.ContainsKey(go.name);
    if (containsKey)
    {
        SceneDictionary[go.name] += 1;
    }
else
{
```