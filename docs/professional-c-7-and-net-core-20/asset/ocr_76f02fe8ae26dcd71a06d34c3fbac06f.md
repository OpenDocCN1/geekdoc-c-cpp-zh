```
LogBarrierInformation("sending signal and wait for all*", barrier);
barrier.SignalAndWait();
LogBarrierInformation(" waiting completed", barrier);
}
barrier.RemoveParticipant();
LogBarrierInformation("Finished task, removed participant*", barrier);
}
```

With the Main method, a Barrier instance is created. In the constructor, you can specify the number of participants. In the example, this number is 3 (numberTasks + 1) because there are two created tasks, and the main method is a participant as well. Using Task.Run, two tasks are created to fork the iteration through the collection into two parts. After starting the tasks, using SignalAndWait, the main method signals its completion and waits until all remaining participants either signal their completion or remove themselves as participants from the barrier. As soon as all participants are ready with one iteration, the results from the tasks are zipped together with the Zip extension method. Then the next iteration is done to wait for the next results from the tasks (code file BarrierSample/Program.cs):

```
static void Main()
{
const int numberTasks = 2;
const int partitionSize = 1000000;
const int loops = 5;
var taskResults = new Dictionary<int, int[]>()
with new Initializing<loops>();
for (int i = 0; i < loops; i++)
data[i] = new List<string>(FillData(partitionSize * numberTasks));
}
```

```
var barrier = new Barrier(numberTasks + 1);
LogBarrierInformation("initial participants in barrier", barrier);
for (int i = 0; i < numberTasks; i++)
{
barrier.AddParticipant();
int jobNumber = i;
taskResults.Add(jobNumber, new int[loops][]);
for (int loop = 0; loop < loops; loop++)
{
taskResult[i, loop] = new int[26];
}
}
Task.Run(() => CalculationTask(jobNumber, partitionSize, barrier, data, loops, taskResults[jobNumber]));
}
```

```
for (int loop = 0; loop < 5; loop++)
{
LogBarrierInformation("main task, start signaling and wait*", barrier);
barrier.SignalAndWait();
LogBarrierInformation("main task waiting completed*", barrier);
List<int[]> resultCollection1 = taskResults[0];
int[] resultCollection2 = taskResults[1];
var resultCollection = resultCollection1.Zip(resultCollection2, (c1, c2) => c1 + c2);
char ch = 'a';
int sum = 0;
foreach (var x in resultCollection)
{
Console.WriteLine("{0}({1}), count: {2}");
}
```