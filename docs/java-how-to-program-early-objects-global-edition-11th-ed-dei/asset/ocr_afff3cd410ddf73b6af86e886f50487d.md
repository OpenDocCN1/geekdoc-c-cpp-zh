this case, we disable the goButton so the user cannot launch another Fibonacci-Task until the current one completes, then we clear the fibonacciLabel (so an old result is not displayed when a new FibonacciTask begins).

+   Lines 44–47 use Task method setOnSucceeded to register a listener (implemented as a lambda) that's invoked when the Task enters the succeeded state—that is, when the Task successfully runs to completion. In this case, we call the Task's getValue method (from interface Worker) to obtain the result, which we convert to a String, then display in the FibonacciLabel. Then we enable the goButton so the user can start a new FibonacciTask.

You also can register listeners for a Task's canceled, failed and scheduled states.

Finally, lines 50–53 use an ExecutorService to launch the FibonacciTask (line 52), which schedules it for execution in a separate worker thread. Method execute does not wait for the FibonacciTask to finish executing. It returns immediately, allowing the GUI to continue processing other events while the computation is performed.

# Method nextNumberButtonPressed

If the user clicks the Next Number button, method nextNumberButtonPressed (lines 63–72) executes. Lines 66–67 update the nthLabel to show which Fibonacci number is being displayed, then update nthFibonacciLabel to display n's value. Next, lines 68–71 add the previous two Fibonacci numbers stored in n1 and n2 to determine the next number in the sequence (which will be displayed on the next call to nextNumberButtonPressed), update n1 and n2 to their new values and increment number.

The code for these calculations is in method nextNumberButtonPressed, so they're performed on the JavaFX application thread. Handling such short computations in this thread does not cause the GUI to become unresponsive, as with the recursive algorithm for calculating the Fibonacci of a large number. Because the longer Fibonacci computation is performed in a separate worker thread, it's possible to click the Next Number Button to get the next Fibonacci number while the recursive computation is still in progress.

# 23.11.2 Processing Intermediate Results: Sieve of Eratosthenes

Class Task provides additional methods and properties that enable you to update a GUI with a Task's intermediate results as the Task continues executing in a worker thread. The next example uses the following Task methods and properties:

+   Method updateProgress updates a Task's progress property, which represents the percentage completion.

+   Method updateValue updates a Task's value property, which holds each intermediate value.

Like updateMessage, updateProgress and updateValue are guaranteed to update the corresponding properties in the JavaFX application thread.

# A Task to Find Prime Numbers

Figure 23.26 presents class PrimeCalculatorTask, which extends Task<Integer> to compute the first n prime numbers in a worker thread. As you'll see in the FindPrimesControlIter (Fig. 23.28), we'll bind this Task's progress property to a ProgressBar control so the app can provide a visual indication of the portion of the Task that has been completed.