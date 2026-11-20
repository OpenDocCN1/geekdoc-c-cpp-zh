As we begin to populate our new CountdownTimer with public override, we can make use of MonoDevelop's handy pop-up.

![](bbox=[0.16, 0.14, 0.84, 0.34])

Selecting SetTime automatically fills in the rest of the function with some placeholder code. As the functions are stubbed in, the number of functions appearing in the pop-up is reduced to only the remaining functions waiting to be implemented. The seemingly extra functions ToString(), Equals(), and GetHashCode() are described in Object.cs], which is what every class created in Unity 3D is based on by default. These are provided by default and can be ignored.

```
using UnityEngine;
using System.Collections;
public class CountdownTimer : BaseTimer
{
    public override void BeginTimer()
    {
        throw new System.NotImplementedException();
    }
    public override bool Ended()
    {
        throw new System.NotImplementedException();
    }
    public override bool Equals(object obj)
    {
        return base.Equals(obj);
    }
    public override int GetHashCode()
    {
        return base.GetHashCode();
    }
    public override void SetTime(float t)
    {
        throw new System.NotImplementedException();
    }
    public override string ToString()
    {
        return string.Format("[CountdownTimer]");
    }
}
```