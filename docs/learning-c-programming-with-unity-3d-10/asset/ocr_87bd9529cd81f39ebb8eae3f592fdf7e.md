```
```csharp
using UnityEngine;
using System.Collections;
public class LambdaExpressions : MonoBehaviour
{
    //create a delegate signature like before
    delegate void MyDelegate();
    //Use this for initialization
    void Start ()
    {
        //assign a new delegate and assign the expression at the same
        time
        MyDelegate myDelegatedTask = () => Debug.Log("Hello from
        lambda.");
        //call the new delegated task
        myDelegatedTask();
    }
}
```
```

For some, this code might seem to oversimplify a task. The notation lacks some clarity because there's so little to it, but we'll break down the elements to understand what's going on a bit better. Once we get the hang of lambdas, we'll want to use them in place of anonymous expressions when possible.

The delegate is defined as before with delegate void MyDelegate(). Of course, this returns nothing and takes no parameters, as indicated by void and nothing within the parentheses for the delegate's argument list.

When we create an instance of MyDelegate, we call it myDelegatedTask and use = to assign it to () => Debug.Log("Hello from lambda."). The first two operators are important to see what's going on here. First the () should match the signature of the delegate we're instantiating. MyDelegate() had no arguments, so the () following the = assignment operator take no arguments. Then we use the => lambda operator to tell myDelegatedTask what it's to do when it's called. In this case, we're assigning it to Debug.Log("Hello from lambda.").

Finally, to get the result of the expression, we call on myDelegatedTask(); to get the hello message printed out to the Unity's Console panel.

To add in an argument to the lambda expression, we can use the following code:

```
```csharp
public class LambdaExpressions : MonoBehaviour
{
    delegate void MyDelegate(int i);
    //Use this for initialization
    void Start ()
    {
        MyDelegate myDelegatedTask = (x) => Debug.Log(x * x);
        myDelegatedTask(5);
    }
}
```
```

Now we should see a reflection of what was being used in the 1930s. Mathematicians used (x) -> x * x, and today we can use (x) => x * x; in our code. Of course, this isn't the best way to use a lambda to get a value. More commonly, we'd see something where the lambda returns a value.

```
```csharp
//Use this for initialization
delegate int MyDelegate(int i);
void Start ()
{
    MyDelegate myDelegatedTask = (x) => x * x;
    int y = myDelegatedTask(5);
    Debug.Log(y);
}
```
```