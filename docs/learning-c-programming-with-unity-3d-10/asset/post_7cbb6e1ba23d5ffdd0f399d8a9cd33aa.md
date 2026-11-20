
```csharp
ice
}
}
```

Then a way to communicate to an affected target how it was damaged in a DamageInfo.cs is as follows:

```csharp
using UnityEngine;
using System.Collections;
namespace AGameCo.ZGame
{
    public struct DamageInfo
    {
        public DamageType damageType;
        public int damageAmount;
    }
}
```

Then finally a way to set and apply that damage between objects in Damage.cs is as follows:

```csharp
using UnityEngine;
using System.Collections;
namespace AGameCo.ZGame
{
    public class Damage {
        public DamageInfo GetDamage(DamageType dType, int amount)
        {
            DamageInfo damageInfo = new DamageInfo();
            damageInfo.damageType = dType;
            damageInfo.damageAmount = amount;
            return damageInfo;
        }
    }
}
```

These all coordinate together to make Damage apply to them and work on zombies. The general theme here should be grouped together in a namespace and directory called Damage. So a Zombie.cs should live in namespace Zombie and its own directory Zombie.

```csharp
using UnityEngine;
using System.Collections;
using AGameCo.ZGame.Damage;
namespace AGameCo.ZGame.Zombie
{
    public class Zombie : Behavior
    {
        private int hitPoints = 10;
        public void OnTakeDamage(DamageInfo damage)
        {
            hitPoints -= damage.damageAmount;
        }
    }
}
```

Include the Damage namespace by adding a directive. Now Zombie can make use of all of the different types and systems found in that namespace. By building up directories and systems like this, we can limit the number of lines of code in each class. However, when systems get very complex, it's also handy to break down a class into multiple files using the partial keyword.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_669_0.png)

## 8.12.4 Using Partial

Modify zombie.cs to public partial class Zombie : Behavior and then create a new C# script file called InitZombie.cs, which could contain one function. The partial keyword will allow us to break apart a single class across multiple different files. The reason for this is to allow you to spread your work across multiple files.

```csharp
using UnityEngine;
using System.Collections;
namespace AGameCo.ZGame.Zombie
{
    public partial class Zombie : Behavior
    {
        void InitZombie()
        {
            //create a zombie here.
        }
    }
}
```

This allows you to have one location for the initialization of the Zombie class. In our scene, we can add a ZGame.cs based on Behavior to the Main Camera. Handy shortcuts like this allow for a huge amount of expediency. This allows for a single class to have many functions and options without needing to cram them all into a single file.

```csharp
using UnityEngine;
using System.Collections;
using AGameCo;
using AGameCo.ZGame;
using AGameCo.ZGame.Zombie;
using AGameCo.ZGame.Damage;
public class ZGame : Behavior
{
    //Use this for initialization
    void Start ()
    {
        Zombie stubs = new Zombie();
        stubs.InitZombie();
    }
}
```

This uses all of the new namespaces, and when we create a new Zombie(), we have access to the InitZombie(); function. Again, now we're free to inspect the code in that function in a solitary class. This also means that we can avoid any side effects as that can sometimes lead to unexpected behaviors.

A large project can have many dozens of directories and hundreds of files. Each file can be trimmed down to just a few lines of code or a short collection of a few functions that are closely related. It's up to you to decide on how these are organized, but in the end a project that starts off simple will almost always grow into a beast if you start off with writing large monolithic files.

It's easy to make namespaces, and it's also easy to get carried away. Once you've gone more than four or five levels deep, you might be making too much work for yourself. Something like AGameCo.ZGame.Damage.Magic.Spell.Scrolls is certainly a bit too much. Keeping things simple should always be a primary focus. Making specialized code for very specific tasks should be handled in a more generalized way.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_670_0.png)

A simple layout can end up being many different folders, each one containing any number of related classes and partial classes designed to work together. It's also important to keep your C# script files separated from your game assets.

You should be managing these files in some form of source control. This allows your heavy assets like art and audio to run on a different version control system from your code. Combining binary files like an image with text files makes for a messy version control system. Art files also tend to take up a lot more space than text files. Large files that make pulling an update from a server take a long time. In the interest of keeping code versioning quick, it's best to keep the two under different revision control servers.

By starting a project with isolated classes and functions, it's harder to create cross-dependent functions. If funcA() relies on funcB() setting a variable before it's able to update properly, you can run into various timing problems. Different devices operate slightly differently, and variables may or may not have an expected value before another function is called.

## 8.12.5 Refactoring

When you've decided that a class or type name needs to change, the work to change it has multiplied once the name has spread across many different files. Searching for every place that a particular name appears isn't always so easy.

A Find and Replace will easily find something like Damage in DamageType and DamageInfo. This means inspecting each instance and deciding whether or not it should be changed. So long as the name only appears in a few places, this might not be too bad. If the word were more common, then you might be looking at many dozen instances that can easily lead to creating bugs.

The Refactor tool in MonoDevelop as well as many other IDEs was created to help this process. A refactor is aware of the name's use and where it appears. Because of this, it's easy to find any instance of a name and allow you to make global changes.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_671_0.png)

If we right click on a class name, we can pick Refactor → Rename. This is followed by a dialog asking what we would like to rename the class to.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_671_1.png)

To see what files it's touching and what it's changing, we can use the Preview button that opens the following dialog box.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_672_0.png)

This shows us each place the DamageInfo class makes an appearance. In this project, we can see that it's appearing several times in Damage.cs as well as once in DamageInfo.cs and Zombie.cs. We can expand each entry to see what the line will look like before and after the refactoring is done.

This works the same for fields in a class. If we had a Weapon base class that just stored some information for Ammunition and Damage, we'd be able to see the refactor work across multiple classes.

```csharp
using UnityEngine;
using System.Collections;
namespace AGameCo.ZGame.Weapon
{
    public class Weapon
    {
        public int Ammunition;
        public int Damage;
    }
}
```

An important test is to check if refactoring will broadly search for the appearance of the word Ammunition.

```csharp
using UnityEngine;
using System.Collections;
namespace AGameCo.ZGame.Items
{
    public class Ammo : Pickups
    {
        public int Ammunition;
    }
}
```

Here we show two different classes: Weapon and Ammo. The Weapon class keeps track of the number of times the weapon can be used. The number for this record is Ammunition. The Ammo class stores a number of Ammunition which we can use to resupply the player with more firepower.

This situation shows a Shotgun inheritance from Weapon. Here we see that the Shotgun has a function making use of the Ammunition inherited from the Weapon parent class. Find and replace in files will also find Ammunition in the Ammo class. However, Refactor is smarter than that.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_673_0.png)

The Refactor sees only the places where the Ammunition is used and makes the proper changes to the objects related to the use of Ammunition in relation to the class it's actually being used in. The context is clearly related to the Weapon class and its children, not in unrelated classes like the Ammo pickup item.

## 8.12.6 What We've Learned

Creating and using a structure for your game takes a lot of experience and practice. Coming to a final decision on structure before you've started writing the code for your game is unlikely. By creating namespaces and writing small classes in each one, you're also giving yourself a much easier way to re-organize the files into new namespaces and new directories.

Even after things get established, it's not so difficult to make widespread changes. One of the best ways for making these changes is by keeping categories and types clearly separated. Ensuring that the crossover between classes is limited to only specific functions is difficult, but no less important.

The less each class needs to depend on another class to operate, the less chance you have of one object causing a cascade of errors. If each function can act on its own, then you have a better chance of preventing bugs. If a class can be fragmented into many different parts, then assigning work to different team members is easier.
