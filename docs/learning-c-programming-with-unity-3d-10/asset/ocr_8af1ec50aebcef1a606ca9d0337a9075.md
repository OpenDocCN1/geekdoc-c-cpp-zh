The reason for this is the connection between the argument passed to `StartsATask()` and where the delegate function came from. The `StartsATask()` function can't see what the function belongs to, only that `delegateCaller` has an assignment. Just because there's something assigned to that argument doesn't mean that the instance that did the assignment is known.

To modify this behavior, we'd need to make the task with a callback less specific, but this has some more awkward drawbacks. We're in the SimpleCallback class. We can add a function called `PersonalCall()` to this class and be specific when calling it after a task.

```
```csharp
void Start ()
{
    StartCoroutine(StartsPerClassTask(this));
}
public void PersonalCall()
{
    Debug.Log ("This is function");
}
IEnumerator StartsPerClassTask(SimpleCallback callThis)
{
    Debug.Log("starting");
    yield return new WaitForSeconds(1);
    Debug.Log("finishing");
    //this is quite specific
    callThis.PersonalCall();
}
```
```

In the above code, a class can be assigned to the function, by using the `this` keyword. Unfortunately, we need to call a specific function in the class when the task is done. This does accomplish calling a function after a task is complete, but it's inelegant and not reusable. What makes a callback useful is our being able to assign different functions to get the callback from the function. A more generic approach is required to make this more flexible.

# 7.20.2 Dynamic Callback Assignment

To gain some flexibility, we're going to want to be able to switch what function is called back. This means that different coroutines can be launched with different calls being made when they complete, which also means some differences in how the task-related is created.

```
```csharp
public class SimpleCallback : MonoBehaviour
{
    delegate void delegateCaller();
    public void PersonalCall()
    {
        Debug.Log ("wassap?");
    }
    public void BusinessCall()
    {
        Debug.Log ("Thank you for calling.");
    }
    void Start ()
    {
        StartCoroutine(StartsATask(PersonalCall));
        StartCoroutine(StartsATask(BusinessCall));
    }
    IEnumerator StartsATask(delegateCaller callThis)
    {
        Debug.Log("starting");
```
```