| Name | Date Modified | Type | Size |
|---|---|---|---|
| Assets | 7/21/2013 4:06 AM | File folder | |
| Library | 7/21/2013 4:06 AM | File folder | |
| ProjectSettings | 7/21/2013 2:48 AM | File folder | |
| Temp | 7/21/2013 4:06 AM | File folder | |
| Assembly-CSharp.csproj | 7/21/2013 2:49 AM | Visual C# Proj... | 3 KB |
| Assembly-CSharp-vs.csproj | 7/21/2013 2:49 AM | Visual C# Proj... | 3 KB |
| DirectX.sln | 7/21/2013 2:48 AM | Microsoft Visual S... | 2 KB |
| DirectX.vcxproj | 7/21/2013 2:48 AM | Microsoft Visual S... | 2 KB |
| DirectX.vcxproj.filters | 7/21/2013 2:48 AM | Microsoft Visual S... | 2 KB |
| MyFile.txt | 7/21/2013 4:06 AM | Text Document | 1 KB |

![](bbox=[0.22, 0.24, 0.56, 0.4])

Opening the MyFile.txt will open the file in your usual text editor; in my case, it was Notepad. You could imaging writing various bits of information in this, or even begin to read from a text file into your game! This might make writing dialog for an RPG (role-playing game) game a bit easier. You wouldn't have to write all of the text into each object or even code in your game. Reading from a text file would make more sense.

Of course, we'll have to do more work to get the most out of reading and writing to text files, but this is just the beginning. We'll move on to more sophisticated tricks later on. This is just a glimpse into what we can do by accessing the different parts of the libraries available to us.

# ## 4.5.2 Ambiguous NameSpaces

The names of functions from libraries, should have unique names for each function. However, what happens if Unity 3D and System used the same name?

One of the many tools is a simple random number generator. The `Random.Range();` function was written by the Unity 3D programmers and requires a minimum and a maximum number. There's also a Random provided inside of System written by Microsoft which does a similar thing.

```
using UnityEngine;
using System;
```

However, if we add `using System;` to the list of directives, as in the above code sample, we'll get an error telling there's an ambiguous reference between `UnityEngine.Random` and `System.Random`.

```
int rand = Random.Range(0, 10);
```

![](bbox=[0.24, 0.82, 0.75, 0.87])