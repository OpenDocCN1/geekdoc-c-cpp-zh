
This example is found in the Architecture directory in the Unity 3D Projects resources for this book. Although we're not necessarily going to be writing too much code for this chapter, it is a nice reference to look at; should you feel, you need to follow along with the actual files.

## 8.12.1 Planning Structure

Even the smallest project can be a huge undertaking. There's almost no such thing as overly organized when it comes to programming. When programming is well organized, it also becomes much easier to both read and write. Your specific tasks become precise and sometimes more simple.

The root or base of your game should be named something fairly generic, but something you can remember. Most often it's your team or company's name such as AwesomeGameCo or perhaps AwesomeGameSystem. This serves as a container for the most generic functions and classes for your project. We'll come back to what sort of classes should live in this namespace.

If you intend to make only one game ever, then a game-specific namespace may not be necessary, but I'm sure that you've gotten bigger vision than that. After a broad namespace, a slightly more specific namespace for your game should be considered. So we might be looking at AwesomeGameCo.ZombieGame that would contain classes which are in particular useful for a zombie game.

ZombieGame should be composed of more classes and functions that are specific to a zombie game, but not to implement an actual zombie. The ZombieGame namespace should implement things like starting the game, creating a scene, and observing and ending the game. Inside the ZombieGame namespace, you can implement more specific namespaces for scene management, player management, input managers, and so on.

The different categories are intended to separate your classes into categories to prevent the overlapping of tasks. If something in the zombie animation is talking to the network to update a score, then you've got a chance for problems.

The purpose of a namespace is to create a structure of organization for the different tasks in your game, for example, a namespace for the player, the environment, effects, monsters, and weapons. Each major category should have its own namespace.

## 8.12.2 Fixing Namespaces

You may have noticed that MonoBehaviour uses a particular spelling which isn't common in American English. If this bothers you, it can easily be fixed, with a starting namespace for your own Game Company.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_664_0.png)

Here we can create a simple renaming of MonoBehaviour to Behavior.

```csharp
using UnityEngine;
using System.Collections;
namespace AGameCo
{
    public class Behavior : MonoBehaviour
    {
    }
}
```

This means you can inherit from Behavior rather than MonoBehaviour for your own classes if the spelling has been bothering you.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_665_0.png)

Inside of a ZGame directory under your GameCo directory, you can give the following GameInit class a base class of Behavior rather than MonoBehaviour so long as you add the using AGameCo; directive.

```csharp
using UnityEngine;
using System.Collections;
using AGameCo;
public class GameInit : Behavior {
    //Use this for initialization
    void Start () {

    }
    //Update is called once per frame
    void Update () {

    }
}
```

This works in the same way as MonoBehaviour; however, it's shorter and not spelled with an extra u. Therefore, we can use a namespace to make a generalization of other classes for our benefit. The AGameCo namespace can also be used to store general information for your game. A GameInfo.cs class could contain the following:

```csharp
using UnityEngine;
using System.Collections;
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

Of course, this code can be expanded considerably to include much more information, but, as a general idea, this is an interesting concept to follow. If you're planning on collecting user data, then a GameInfo class at the root of AGameCo's namespace is a good place to start.

So why AGameCo and not AwesomeGameCompany? Shorter names are far more easy to type. There's also the simple fact that more letters means more space is needed. Keeping all of your naming short helps prevent giant namespaces.

Of course, some naming conventions and coding standards dictate using full names. The decision to use long names is up to you for your own project. In some cases, long names can make more sense. In terms of clarity and description, long names can make sure that you know what object you are referencing. Shorter names can mask the true purpose of a class or namespace. In either situation, if it's your project, then feel free to do as you will. If you're working with code already in place, then go with the flow and try not to upset the status quo.

The AGameCo namespace is also a good place to store any number of structs. In a GameStats.cs, you can have a short struct that looks like the following:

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

And that's it, by limiting the scope of each class, you limit the number of places you need to look to find where the GameStats struct was created. It's in GameStats.cs; no need to look anywhere else. This means that the previous GameInfo.cs can use the GameStats struct.

```csharp
using UnityEngine;
using System.Collections;
namespace AGameCo
{
    public class GameInfo
    {
        private int timesPlayed;

        public int TimesPlayed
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
        public GameStats GetGameInfo()
        {
            GameStats gameStats = new GameStats();
            gameStats.timesPlayed = timesPlayed;
            return gameStats;
        }
    }
}
```

Now we can write a GetGameInfo() function in the GameInfo class. So a namespace can couple structs with classes in a neatly organized system. Naming classes and files is easier when you have to worry about only one object at a time in each file. Also notice if you're using the namespace AGameCo, you don't need to add the using AGameCo; directive. Adding in the namespace both uses that namespace and extends its contents.

This also makes errors easier to spot when you're only looking at a few dozen lines of code. If the struct GameStats lives in GameStats.cs and has only a few lines of code, how can this break? Debugging a file with just a few lines of code to inspect is much easier as well.

When you're working with a version control system, you can check who was the last to modify the GameStats.cs file and what he or she had changed. So if something breaks in that file, you know who to ask about the change and why it was made.

NOTE: Some version control systems have a built-in blame feature. If you're working with a large team, then this might be a preferred system to use to tell people that they have something to fix. If they take too long to get around to fixing their bug, then you can shoot a Nerf dart at them as motivation.

## 8.12.3 Namespace and Directory Structure

Directories for your classes add to the structure of the project. It's a good practice to keep the names of the directories matching the names of the classes and namespaces. For instance, if you started adding a few different classes to ZGame like an enum for picking a different effect when hit by a bullet, knife, or other weapon in a DamageType.cs:

```csharp
using UnityEngine;
using System.Collections;
namespace AGameCo.ZGame
{
    public enum DamageType : byte
    {
        bullet,
        knife,
        axe,
        rocket,
        fire,
```
