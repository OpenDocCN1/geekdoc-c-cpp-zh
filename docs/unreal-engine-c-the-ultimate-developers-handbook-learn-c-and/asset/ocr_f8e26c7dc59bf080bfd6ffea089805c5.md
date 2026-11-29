Notice we needed to pass in a float parameter, because this Delegate is designed for functions with a single float parameter. Because the callback function, SetRotationRate , returns a float , the call to Execute will return the value returned by the function. We store this in the local variable PreviousRotationRate , because this is what the callback function returns. We finally make use of our printf macro we created and added to FirstGame.h to print the previous rotation rate value to the screen. Compile this code, then in the Unreal Engine editor, add the following to the Event Graph :

![](bbox=[0.266, 0.306, 0.735, 0.513])

Now press Play and test out our code with the T key. The rotating Actor's rotation will speed up to 180 degrees per second. The previous value of 45.0 will be printed to the screen as well.

Dynamic Delegates are useful, but the most versatile (and slowest performing) type of Delegate is the Multicast Delegate.

# Binding to Dynamic Multicast Delegates

While Dynamic Delegates can be saved/loaded in Blueprints and thus bound there, Multicast Delegates can have multiple functions bound to them. Executing them results in all the functions bound to them being called at the same time. We will create a Dynamic Multicast Delegate now. In MainCharacter.h , add:

```
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FDyna micMulticastRotateDelegate, bool, bPlaySound);
```