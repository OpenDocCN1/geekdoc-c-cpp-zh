The unusual use of an inner function can also be used to create an IEnumerator function to use as a co-routine. This can allow this one function to remain self contained. In previous examples the functions used in a coroutine were all separate functions.

The parameter of the delayedCall is an Action which is a type of Delegate. To start the coroutine, we assign a lambda function in the delayedCall parameter in the StartCoroutine() function. An Action is a type of Delegate. Remember that we normally have to define a delegates signature before we can use it. An Action is basically a collection of predefined delegate functions.

```
void UseMoreActions()
{
    int delay = 0;
    IEnumerator delayedCall(Action<int, int> action, int a, int b, float delayTime)
    {
        yield return new WaitForSeconds(delayTime);
        action(a, b);
    }
    Action<int, int> mult = (a, b) =>
    {
        Debug.Log("a * b = " + (a * b));
    };
    Action<int, int> add = (a, b) =>
    {
        Debug.Log("a + b = " + (a + b));
    };
    Action<int, int> sub = (a, b) =>
    {
        Debug.Log("a - b = " + (a - b));
    };

    StartCoroutine(delayedCall((a, b) => Debug.Log("a: " + a + " b: " + b), 2, 3, delay++));
    // a: 2 b: 3
    StartCoroutine(delayedCall(mult, 3, 5, delay++));
    // a * b = 15
    StartCoroutine(delayedCall(add, 7, 13, delay++));
    // a + b = 20
    StartCoroutine(delayedCall(sub, 23, 7, delay++));
    // a - b = 16
}
```

Some of the fun here is the reusing of code inside of a function. Three specific Actions are used in the above example: a mult, add, and sub. These print out a result after a delay provided by a co-routine. Without writing any additional code the above could continue to print many more lines of math once a second.

The Action has many pre-defined variations for incipient parameters. Func is another type of delegate that has a return value. The Func is an Action with a return value. When defining a Func you may notice that the auto-complete provided by Visual Studio has some additional notation.

![](bbox=[0.3, 0.77, 0.65, 0.81])

One of the options includes out TResult as one of the many provided overrides.

```
Func<int, int> intOutFunc = (x) => x * x;
int result = intOutFunc(3);
Debug.Log(result);
// 9
```