```
bool live = true;

StartCoroutine(KillCoRoutineIn(5f));
StartCoroutine(RepeatTimer(0.2f));
```

```
IEnumerator KillCoRoutineIn(float delay)
{
    Debug.Log("Kill Switch to Hit in " + delay + " seconds");
    yield return new WaitForSeconds(delay);
    live = false;
    Debug.Log("Coroutine killed.");
}
```

```
IEnumerator RepeatTimer(float delay)
{
    while (live)
    {
        Debug.Log("Repeating...");
        yield return new WaitForSeconds(delay);
    }
}
```

# 7.18.3 Arrays of Delegates

Timers that call a function when they're finished are useful in many ways. We could make a modification to the co-routine to accept an array of delegates. In addition, the delegates can also have a return type to change the behavior of the coroutine.

```
delegate float ThingsToDo(string thing);
IEnumerator DoingTheThings(ThingsToDo[] things)
{
    Debug.Log("Doing the things: " + Time.fixedTime);

    foreach (ThingsToDo thing in things)
    {
        float nextTime = thing.Invoke("Doing the thing.");
        yield return new WaitForSeconds(nextTime);
    }

    Debug.Log("Things done: " + Time.fixedTime);
}
```

In this IEnumerator called DoingTheThings() we have a parameter which is an array of ThingsToDo. As we've seen before, delegate functions can be useful in many different situations. For this we'll use them to some very basic tasks. A delegate is simply a redirection of a function as a variable.