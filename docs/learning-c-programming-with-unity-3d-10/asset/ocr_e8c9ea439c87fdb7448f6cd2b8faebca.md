```
{
    return ToasterName;
}
set
{
    ToasterName = value;
}
}
public void SayHello()
{
    Debug.Log("howdy doody do.");
}
}
```

Because Toaster doesn't have MonoBehaviour to inherit from, you lose print(). Thankfully, Debug.Log() is found in the UnityEngine directives that are handy when it comes to finding useful functions. In your game, you might want the sayHello() function play a sound and play some animation to make this function more meaningful. The interesting thing here is that we do need to make any interface members public.

The accessor for ThingName is a public string. The SayHello() function is also public.

```
using UnityEngine;
using System.Collections;
public class Zombie : MonoBehaviour, IThing
{
    string ZombieName
    public string ThingName
    {
        get
        {
            return ZombieName;
        }
        set
        {
            ZombieName = value;
        }
    }
    public void SayHello()
    {
        print("brains");
    }
    void Start ()
    {
    }
    void Update ()
    {
    }
}
```

In our Zombie, which also implements the IThing interface, add the public SayHello() function as well. Of course, the Zombie doesn't share the same ideas as the Toaster, so his greeting should be different. Having different classes have the same function identifiers but with differing operations within the function is what allows us to maintain consistency.