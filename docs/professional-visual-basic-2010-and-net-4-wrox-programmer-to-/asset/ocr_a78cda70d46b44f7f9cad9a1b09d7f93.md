# TABLE 33-3: Initial States for a Task Instance

| VALUE | DESCRIPTION |
| :--- | :--- |
| TaskStatus.Created | A Task instance created using the Task constructor has this initial state. It will change once there is a call to either Start or RunSynchronously, or if the task is canceled. |
| TaskStatus.WaitingForActivation | This is the initial state for tasks created through methods that allow the definition of continuations — that is, tasks that aren't scheduled until other dependent tasks finish their execution. |
| TaskStatus.WaitingToRun | This is the initial state for a task created through TaskFactory.StartNew. It is waiting for the specified scheduler to pick it up and run it. |

Next, the task status can transition to the TaskStatus.Running state, and finally move to a final state. If it has attached children, it isn’t considered complete and will transition to the TaskStatus.WaitingForChildrenToComplete state. Once its children tasks complete, the task moves to one of the three possible final states shown in Table 33-4.

# TABLE 33-4: Final States for a Task Instance

| VALUE | DESCRIPTION |
| :--- | :--- |
| TaskStatus.Canceled | A cancellation request arrived before the task started its execution or during it. The IsCanceled property will be True. |
| TaskStatus.Faulted | An unhandled exception in its body or the bodies of its children made the task end. The IsFaulted property will be True and the Exception property will be non-null and will hold the AggregateException that caused the task or its children to end prematurely. |
| TaskStatus.RanToCompletion | The task completed its execution. It ran to the end of its body without being canceled or throwing an unhandled exception. The IsCompleted property will be True. In addition, IsCanceled and IsFaulted will be both False. |

# Using Tasks to Parallelize Code

In a previous example, you used Parallel.Invoke to launch two subroutines in parallel:

`Parallel.Invoke(Sub() GenerateAESKeys(), Sub() GenerateMD5Hashes())`

It is possible to do the same job using two instances of Task, as shown in Listing 33-13. Working with instances of Tasks offers more flexibility to schedule and start independent and chained tasks that can take advantage of multiple cores.

```
# LISTING 33-13: Working with tasks

```vb
' Create the tasks
Dim t1 = New Task(Sub()) GenerateAESKeys()
Dim t2 = New Task(Sub()) GenerateMD5Hashes()
' Start the tasks
t1.Start()
t2.Start()
' Wait for all the tasks to finish
Task.WaitAll(t1, t2)
```
```