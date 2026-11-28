```
{
    CreatePosts = 1 << 0, // 1 or 00000001
    EditOwnPosts = 1 << 1, // 2 or 00000010
    VoteOnPosts = 1 << 2, // 4 or 00000100
    EditOthersPosts = 1 << 3, // 8 or 00001000
    DeletePosts = 1 << 4, // 16 or 00010000
    CreateThreads = 1 << 5, // 32 or 00100000
    Suspended = 1 << 6, // 64 or 01000000
}

// Note we can also add in "shortcuts" here:
None = 0,
BasicUser = CreatePosts | EditOwnPosts | VoteOnPosts,
Administrator = BasicUser | EditOthersPosts | DeletePosts | CreateThreads
}
```

# A Practical Example

Before you start thinking, “Well that’s completely useless,” let me show you why these are so useful. The | operator can be used to “turn on” a bit in the bit field:

```
ForumPrivileges privileges = ForumPrivileges.BasicUser;
privileges |= ForumPrivileges.Suspended; // Turn on the 'suspended' field
```

The & operator can be used to check if a particular flag is set, using some simple trickery:

```
bool isSuspended = (privileges & ForumPrivileges.Suspended) == ForumPrivileges.Suspended;
```

The trick is going on here that if we do a bitwise and operation with something that only has one bit set to true, it will either become all 0’s, which indicates that the field was not set, or if the field was set, we’ll get back the value of the field we were checking for, turning all other fields to 0.

Using a combination of the & and the ~ operators, we can turn off a particular field:

```
privileges &= ~ForumPrivileges.Suspended;
```

You can also toggle a field using the ^ operator:

```
privileges ^= ForumPrivileges.DeletePosts;
```

# Reflection

C# has the ability to inspect elements of executable code, and explore what types are in an assembly. They can see the methods, properties, and variables it contains, even while your program is running. The ability to have code analyze the structure of other code is called reflection.

The biggest use for reflection is when you want to look at an unknown assembly or object. Not every program has a use for this. Most won’t. Doing this is always slower than directly accessing the code.

Having said that, there are still times where it is useful. To name a few examples, a unit testing framework might want to dig through an assembly to find any method that ends with the word “Test” or have a Test attribute applied to them, or a plugin system might want to find all classes in a DLL that implements a specific interface. Reflection can also be used to bend the rules, like calling a private method from outside the type it belongs to (a great way to shoot yourself in the foot).

The core class used in reflection is the Type class. The Type class represents a compiled type on the .NET Framework, including classes, structs, or enumerations.

For any given type, you can use the typeof keyword to get the Type object that represents it: