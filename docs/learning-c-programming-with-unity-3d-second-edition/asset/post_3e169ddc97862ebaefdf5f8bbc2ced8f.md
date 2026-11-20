
With the above, we can see the statement `StartCoroutine(DelayAStatement())`. This starts the `IEnumerator` function. Functions defined with the `IEnumerator` return type and is identified must have a `yield` return somewhere in the body of the function.

In the DelayAStatement code block, we see that it starts with `Debug.Log("Started at:" + Time.fixedTime);` followed by the `yield` statement. The yield statement `return new WaitForSeconds();` creates a concurrent task that then pauses the DelayAStatement code block at the yield. Once the yield is done, it releases the function's operation and allows it to move to the next statement. It's also worth looking at starting multiple Concurrent co-routines.

```
void UseMultipleDelayAStatements()
{
    for (int i = 0; i < 3; i++)
    {
        StartCoroutine(MultiDelayAStatement(i));
    }
}
```

```
IEnumerator MultiDelayAStatement(int i)
{
    Debug.Log(i + ") DelayAStatement Started at:" + Time.fixedTime);
    yield return new WaitForSeconds(3.0f);
    Debug.Log(i + ") DelayAStatement Finished at:" + Time.fixedTime);
}
```

With the above code, we have the following output. Note that we're changing the Debug.Log() to include an index to identify each of the MultiDelayAStatement() functions as they are executed.

![](img/c2d973d966e3bd0374c67db0671bafd0_576_0.png)

The three concurrent tasks 0, 1, and 2 started in order. After their WaitForSeconds(), they finish in the same order. Concurrent co-routines are useful for a good number of tasks including setup with events and timings.

## 7.18.2. Setting Up Timers

So as a game play engineer, you're going to write a lot of code. Writing a timing function should be something you do once. With that in mind, you'll want it to be flexible; what you write should be easy to reuse. A good timing function should be something you can use to time explosions in a game, separate waves of monsters, or even just count down some numbers on screen. What each of these have in common, is a flexible amount of time, so we'll use a float for that. And some sort of action when the time has run out.

```
void TheAction()
{
    Debug.Log("Doing the thing!");
}

void UseTimedAction()
{
    StartCoroutine(TimedAction(3f, TheAction));
}

private IEnumerator TimedAction(float time, Action action)
{
    yield return new WaitForSeconds(time);
    action?.Invoke();
    /* then gets called here after wait */
}
```

The UseTimedAction() is called in the Start() of the script in the scene. A function named TheAction() which does a thing, is assigned as a variable to the TimedAction() function in the Coroutine. The Action type comes from System, as do many useful base types. In this case TheAction just prints out "Doing the thing!" to the Unity 3D debug Console. However, this could just as easily call on a script to set off an explosion, start a race, or let loose a horde of zombies.

```
/* we have two parts here, a delegate
 * and the IEnumerator ValueUpdater
 */
delegate void UpdateValue(float value);

IEnumerator ValueUpdater(float start, float finish, float time, UpdateValue valueUpdated)
{
    /* starting at 0 */
    /* we increment this */
    /* toward 1 */
    float t = 0;
    while (t < 1)
    {
        /* Lerp goes from start value to
         * the finish value using a range
         * from 0 to 1
         */
        float v = Mathf.Lerp(start, finish, t);

        /* increment the t value from
         * 0 to 1
         */
        t += Time.deltaTime / time;

        /* call the event assigned
         * valueUpdated?.Invoke(v);
         */

        /* wait till the end of the frame
         * before starting the while loop
         * again.
         */
        yield return new WaitForEndOfFrame();
    }
}
```

We can make our timers more useful by adding a repeated event to a loop within the coroutine. A Mathf.Lerp takes two values and interprets a value between them using a value from 0 to 1. For instance, you can use the function to quickly get the value half way between 6 and 9 and see it’s 7.5.

```
Debug.Log(Mathf.Lerp(6f, 9f, 0.5f));
// 7.5
```

We call our lerp co-routine using the same StartCoroutine() function calling the value updater.

```
/* starting at a value of 3, we go to 7 in 3 seconds */
StartCoroutine(ValueUpdater(6f, 9f, 3f, GetUpdatedValue));
```

The GetUpdatedValue function starts with 6 and increments toward 9 in 3 seconds. A linear interpolation, or Lerp, isn’t the only option. There’s also LerpAngle, SmoothStep, and LerpUnclamped available in the Mathf library. These share similar parameters with Lerp and can be interchanged quite easily.

Containing a timer within a single function keeps the work contained. A co-routine encapsulates the work in a single function. With the following code, you can have a repeating timer that uses a co-routine instead:

```
float delayTime = 2.0f;
int repeatCount = 5;
StartCoroutine(RepeatTimer(delayTime, repeatCount));
```

```
IEnumerator RepeatTimer(float delay, int repeats)
{
    while (repeats > 0)
    {
        Debug.Log("Starting timer");
        yield return new WaitForSeconds(delay);
        Debug.Log("Restarting Timer");
        repeats--;
    }
}
```

This uses a while loop in IEnumerator RepeatTimer(). The WaitForSeconds() uses an incoming parameter delay to give us some flexibility to decide how long to wait till the RepeatTimer() restarts. When this while loop is restarted, the first statement Debug.Log("Starting timer") is executed immediately.

Any code found before the yield return new WaitForSeconds(); statement will be executed normally. This means that you can set up new GameObjects, add components, and build any number of systems before the yield. Once the WaitForSeconds() statement is finished, all the following lines are then executed normally. Therefore, anything that needs to happen before the timer is reset should happen here.

A coroutine can control another co-routine as well. A variable visible to both can be setup as a kill switch. A co-routine checks if the live bool is true to continue executing the while loop. Another co-routine is set to set that bool to false.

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

## 7.18.3 Arrays of Delegates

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

```
float FirstThing(string thing)
{
    Debug.Log("First thing is:" + thing + " at " + Time.fixedTime);
    return 3f;
}
```

```
float SecondThing(string thing)
{
    Debug.Log("Second thing is:" + thing + " at " + Time.fixedTime);
    return 3f;
}
```

We could have more variations, but in this case two different functions that match the signature of the ThingsToDo delegate are FirstThing and SecondThing. The functions themselves are not very complex, but this doesn't mean your functions couldn't do much more.

```
void UseThingsToDo()
{
    ThingsToDo[] someThings = new ThingsToDo[2] { FirstThing, SecondThing };
    StartCoroutine(DoingTheThings(someThings));
}
```

The delegate ThingsToDo as a type can be used as an array. In this example we're populating the someThings variable with the two functions matching the delegate signature. Then we start the co-routine DoingTheThings with the ThingsToDo array.

![](img/c2d973d966e3bd0374c67db0671bafd0_580_0.png)

When the co-routine is started we get the FirstThing and SecondThing functions are invoked by the same co-routine. The functions are invoked in the order they were added to the delegate array. Each returns a float value which is used to delay calling any following delegate. The system here allows you to set up a queue of actions. Each action can provide its own time before the next function is called.

## 7.18.4 Stopping a Co-Routine

To terminate all co-routines, the StopAllCoroutines(); function will terminate any co-routine in process. In some cases where co-routines aren't used often, stopping anything in process might not have any unexpected side effects.
