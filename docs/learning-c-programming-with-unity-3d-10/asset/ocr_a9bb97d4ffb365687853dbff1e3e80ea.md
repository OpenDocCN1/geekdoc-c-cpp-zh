```
```csharp
namespace AGameCo
{
    public class GameInfo
    {
        private static int timesPlayed;
        public static int TimesPlayed
        {
            get
            {
                return timesPlayed;
            }
            set
            {
                timesPlayed = value;
            }
        }
    }
}
```
```

Of course, this code can be expanded considerably to include much more information, but, as a general idea, this is an interesting concept to follow. If you're planning on collecting user data, then a GameInfo class at the root of AGameCo's namespace is a good place to start.

So why AGameCo and not AwesomeGameCompany? Shorter names are far more easy to type. There's also the simple fact that more letters means more space is needed. Keeping all of your naming short helps prevent giant namespaces.

Of course, some naming conventions and coding standards dictate using full names. The decision to use long names is up to you for your own project. In some cases, long names can make more sense. In terms of clarity and description, long names can make sure that you know what object you are referencing. Shorter names can mask the true purpose of a class or namespace. In either situation, if it's your project, then feel free to do as you will. If you're working with code already in place, then go with the flow and try not to upset the status quo.

The AGameCo namespace is also a good place to store any number of structs. In a GameStats.cs, you can have a short struct that looks like the following:

```
```csharp
using UnityEngine;
using System.Collections;
namespace AGameCo {
    public struct GameStats
    {
        public int timesPlayed;
        public int timesDied;
        public int zombiesKilled;
        public float hoursPlayed;
    }
}
```
```

And that's it, by limiting the scope of each class, you limit the number of places you need to look to find where the GameStats struct was created. It's in GameStats.cs; no need to look anywhere else. This means that the previous GameInfo.cs can use the GameStats struct.

```
```csharp
using UnityEngine;
using System.Collections;
namespace AGameCo
{
    public class GameInfo
    {
        private int timesPlayed;
```
```