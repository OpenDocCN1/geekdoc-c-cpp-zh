# # LEVEL 22

# ## NULL REFERENCES

# ### Speedrun

+   - Reference types may contain a reference to nothing: **null**, representing a lack of an object.
+   - Carefully consider whether null makes sense as an option for a variable and program accordingly.
+   - Check for null with **x == null**, the null conditional operators x?.DoStuff() and x?[3], and use ?? to allow null values to fall back to some other default: x ?? "empty"

Reference type variables like **string**, arrays, and classes don't store their data directly in the variable. The variable holds a reference and the data lives on the heap somewhere. Most of the time, these references point to a specific object, but in some cases, the reference is a special one indicating the absence of a value. This special reference is called a *null reference*.
In code, you can indicate a null reference with the **null** keyword:

```
```
string name = null;
```
```

Null references are helpful when it is possible for there to be no data available for something. Imagine making a game where you control a character that can climb into a vehicle and drive it around. The vehicle may have a **Character** **_driver** field that can point out which character is currently in the driver's seat. The driver's seat might be empty, which could be represented by having **_driver** contain a null reference. **null** is the default value for reference types.

But null values are not without consequences. Consider this code:

```
```
string name = null;
Console.WriteLine(name.Length);
```
```

This code will crash because it tries to get the **Length** on a non-existent string. Spotting this flaw is easy because **name** is always **null**; it is less evident in other situations:

```
```
string name = Console.ReadLine(); // Can return null!
Console.WriteLine(name.Length);
```
```

Did **ReadLine** give us an actual string instance or **null**? You have probably not have encountered it yet, but there are certain situations where **ReadLine** can return null. (Try