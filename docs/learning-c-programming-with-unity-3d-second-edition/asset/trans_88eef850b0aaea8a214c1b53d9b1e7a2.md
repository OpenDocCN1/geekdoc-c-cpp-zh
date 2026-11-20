

有了上面的内容，我们可以看到语句 `StartCoroutine(DelayAStatement())`。这启动了 `IEnumerator` 函数。使用 `IEnumerator` 返回类型定义的函数，在函数体的某处必须有一个 `yield` 返回。

在 DelayAStatement 代码块中，我们看到它以 `Debug.Log("Started at:" + Time.fixedTime);` 开头，后跟 `yield` 语句。yield 语句 `return new WaitForSeconds();` 创建一个并发任务，然后在 yield 处暂停 DelayAStatement 代码块。一旦 yield 完成，它会释放函数的操作并允许其移动到下一条语句。查看启动多个并发协程也是值得的。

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

使用上述代码，我们得到以下输出。请注意，我们正在更改 `Debug.Log()` 以包含索引，以便在执行 `MultiDelayAStatement()` 函数时识别每个函数。

![](img/c2d973d966e3bd0374c67db0671bafd0_576_0.png)

三个并发任务 0、1 和 2 按顺序启动。在它们的 `WaitForSeconds()` 之后，它们按相同顺序完成。并发协程对于许多任务很有用，包括事件和时序的设置。

## 7.18.2. 设置计时器

作为一名游戏工程师，你将编写大量代码。编写计时函数应该是你只做一次的事情。考虑到这一点，你希望它具有灵活性；你编写的内容应该易于重用。一个好的计时函数应该是你可以用来为游戏中的爆炸计时、分隔怪物波次，甚至只是在屏幕上倒计时数字的东西。这些都有共同点，即灵活的时间量，因此我们将使用 float 来表示。以及时间耗尽时执行的某种操作。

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

`UseTimedAction()` 在场景脚本的 `Start()` 中被调用。一个名为 `TheAction()` 的函数（执行某项操作）被赋值为协程中 `TimedAction()` 函数的变量。Action 类型来自 System，许多有用的基础类型也是如此。在此示例中，TheAction 只是将 "Doing the thing!" 打印到 Unity 3D 调试控制台。不过，它同样可以调用脚本来触发爆炸、开始比赛或释放一群僵尸。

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

我们可以通过在协程的循环中添加重复事件，使计时器更有用。Mathf.Lerp 接受两个值，并使用 0 到 1 之间的值来解释它们之间的一个值。例如，你可以使用该函数快速获取 6 和 9 之间的中间值，结果是 7.5。

```
Debug.Log(Mathf.Lerp(6f, 9f, 0.5f));
// 7.5
```

我们使用相同的 `StartCoroutine()` 函数调用值更新器来调用我们的 lerp 协程。

```
/* starting at a value of 3, we go to 7 in 3 seconds */
StartCoroutine(ValueUpdater(6f, 9f, 3f, GetUpdatedValue));
```

GetUpdatedValue 函数从 6 开始，在 3 秒内递增到 9。线性插值，或 Lerp，不是唯一的选择。Mathf 库中还提供了 LerpAngle、SmoothStep 和 LerpUnclamped。这些与 Lerp 共享相似的参数，并且可以非常容易地互换。

将计时器包含在单个函数中可以使工作保持封装。协程将工作封装在单个函数中。使用以下代码，你可以拥有一个使用协程而不是常规计时器的重复计时器：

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

这在 IEnumerator RepeatTimer() 中使用了 while 循环。WaitForSeconds() 使用传入的参数 delay，让我们有灵活性来决定等待多久直到 RepeatTimer() 重新启动。当此 while 循环重新启动时，第一条语句 Debug.Log("Starting timer") 会立即执行。

在 `yield return new WaitForSeconds();` 语句之前的任何代码都将正常执行。这意味着你可以在 yield 之前设置新的 GameObjects、添加组件并构建任意数量的系统。一旦 WaitForSeconds() 语句完成，随后的所有行都将正常执行。因此，任何需要在计时器重置之前发生的事情都应该在这里发生。

协程还可以控制另一个协程。可以设置一个对两者都可见的变量作为杀死开关。协程检查 live 布尔值是否为 true 以继续执行 while 循环。另一个协程被设置为将该布尔值设为 false。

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

## 7.18.3 委托数组

在完成时调用函数的计时器在许多方面都很有用。我们可以对协程进行修改，使其接受一个委托数组。此外，委托还可以具有返回类型来更改协程的行为。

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

在这个名为 DoingTheThings() 的 IEnumerator 中，我们有一个参数，它是 ThingsToDo 的数组。如前所述，委托函数在许多不同的情况下都很有用。为此，我们将使用它们来执行一些非常基本的任务。委托只是将函数作为变量的重定向。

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

我们可以有更多变体，但在此示例中，与 ThingsToDo 委托签名匹配的两个不同函数是 FirstThing 和 SecondThing。这些函数本身并不复杂，但这并不意味着你的函数不能做更多事情。

```
void UseThingsToDo()
{
    ThingsToDo[] someThings = new ThingsToDo[2] { FirstThing, SecondThing };
    StartCoroutine(DoingTheThings(someThings));
}
```

委托 ThingsToDo 作为一种类型可以用作数组。在此示例中，我们用与委托签名匹配的两个函数填充 someThings 变量。然后我们使用 ThingsToDo 数组启动协程 DoingTheThings。

![](img/c2d973d966e3bd0374c67db0671bafd0_580_0.png)

当协程启动时，FirstThing 和 SecondThing 函数会被同一个协程调用。函数按其添加到委托数组的顺序被调用。每个函数返回一个 float 值，用于延迟调用任何后续委托。此系统允许你设置一个操作队列。每个操作可以在下一个函数被调用之前提供自己的时间。

## 7.18.4 停止协程

要终止所有协程，`StopAllCoroutines();` 函数将终止任何正在进行的协程。在某些不常使用协程的情况下，停止任何正在进行的操作可能不会产生任何意外的副作用。

