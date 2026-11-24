![](bbox=[0.152, 0.085, 0.885, 0.205])

Figure 1.4: The compiler evaluates possible constrained overloaded functions from the most to the least constrained.

constrained one. A function with no constraint counts as least constrained as well. In the optional example, we could also have added a restriction to the defaulted destructor, requiring it to be active only for trivially destructible types. My advice is to abstain from that. Don't do inverted requires-clause s! Apply the least constraint principle.

In the current example of optional, the least and most constrained destructor is very easy to determine, for us and for the compiler. What if things get more complicated? For example, sometimes, we have types that do not release their data in the destructor, as they are shared. One example are COM-like objects in Microsoft Windows. A rough sketch of such a class could be this:

```
struct COMlike {
    ~COMlike() {       // Make it not default destructible
        void Release(); // Release all data
    }
    // Some data fields
};
```

Now, we assume that optional should act differently on a type with a Release method. In the destructor, optional should always call Release if the type has such a method. For types without a Release method, the previous behavior applies. If the type in the optional is not trivially destructible, the destructor of the type is called in the destructor of optional. Otherwise, the defaulted default destructor is provided.

The concept HasRelease to detect whether a type has a Release method is, with our current knowledge, quickly written: