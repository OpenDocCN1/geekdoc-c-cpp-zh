ically run faster than when performed in sequence on one core. Though the total time was the compute time for the longer calculation, this is not always the case, as there's overhead inherent in using threads to perform separate Tasks.

The last two outputs show that executing calculations in multiple threads on a single-core processor can actually take longer than simply performing them synchronously, due to the overhead of sharing one processor among the app's threads, all the other apps executing on the computer and the chores the operating system was performing.

```
// Fig. 23.3: AsynchronousTestForm.cs
// Fibonacci calculations performed in separate threads
using System;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace FibonacciAsynchronous
{
public partial class AsynchronousTestForm : Form
{
public AsynchronousTestForm()
{
InitializeComponent();
}

// start asynchronous calls to Fibonacci
private async void startButton_Click(object sender, EventArgs e)
{
outputTextBox.Text =
"Starting Task to calculate Fibonacci(46)\r\n";

// create Task to perform Fibonacci(46) calculation in a thread
Task<DateTime> task1 = Task.Run(() => StartFibonacci(46));

outputTextBox.AppendText(
"Starting Task to calculate Fibonacci(45)\r\n");

// create Task to perform Fibonacci(45) calculation in a thread
Task<DateTime> task2 = Task.Run(() => StartFibonacci(45));

await Task.WhenAll(task1, task2); // wait for both to complete

// determine when that first thread started
DateTime startTime =
(task1.Result.StartTime < task2.Result.StartTime) ?
task1.Result.StartTime : task2.Result.StartTime;

// determine time that last thread ended
DateTime endTime =
(task1.Result.EndTime > task2.Result.EndTime) ?
task1.Result.EndTime : task2.Result.EndTime;

```