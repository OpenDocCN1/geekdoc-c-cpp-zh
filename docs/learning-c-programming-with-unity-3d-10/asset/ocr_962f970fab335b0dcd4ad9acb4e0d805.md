```
yield return new WaitForSeconds(1);
Debug.Log("finishing");
callThis();
}
}
```

To revisit the StartsATask() function, we remove the assignment of the delegateCaller() and leave that up to the StartsATask() function for assignment. The main change here makes this far more flexible. By giving the StartsATask() function another function as an argument, we gain flexibility and reusability. To think about this a bit more, we can pass along variables to the coroutine to have an effect on the functions we pass to it as callbacks.

```
void Start ()
{
 StartCoroutine(StartEndTask(StartingMessage, 3, EndingMessage));
 }
 void StartingMessage()
 {
 Debug.Log("im starting");
 }
 void EndingMessage()
 {
 Debug.Log("im done");
 }
 IEnumerator StartEndTask(delegateCaller startFunc,
 float delay,
 delegateCaller endFunc)
 {
 startFunc();
 yield return new WaitForSeconds(delay);
 endFunc();
 }
```

In the above code, we pass along two different functions and a float. This float value delays the execution of the start and end functions assigned to the coroutine. Of course, this can be expanded to provide any number of callbacks, but this can become somewhat cumbersome.

# 7.20.3 WWW

Now that we've got the basics of how a callback is structured, we might want to put this to some use. Callbacks, as we have seen, are functions passed along to other functions. A function which uses a function as a callback receives a value from that function once the callback is complete.

The WWW class in Unity 3D provides a multitude of functions that allow us to obtain various assets from the Web. We'll want to set up a new WWW delegate. The signature for this will be (WWW www), where the uppercase and lowercase Ws are used throughout Unity's examples, so we may also follow along.

```
public delegate void delegateWWW (WWW www);
void Start ()
{
 StartCoroutine(getWWW("http://unity3d.com/robots.txt", readText));
}
public void readText(WWW www)
{
 Debug.Log(www.text);
}
IEnumerator getWWW(string url, delegateWWW funcWWW)
```