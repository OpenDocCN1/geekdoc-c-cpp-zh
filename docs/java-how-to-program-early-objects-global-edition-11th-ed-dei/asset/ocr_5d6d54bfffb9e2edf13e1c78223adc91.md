# Class TimeData

Class TimeData (lines 10–18) stores two Instant objects representing the start and end time of a task, and provides method timeInSeconds to calculate the total time between them. We use TimeData objects throughout this example to calculate the time required to perform Fibonacci calculations.

# Method startFibonacci for Performing and Timing Fibonacci Calculations

Method startFibonacci (lines 56–66) is called several times in main (lines 26, 27, 36 and 38) to initiate Fibonacci calculations and to calculate the time each calculation requires. The method receives the Fibonacci number to calculate and performs the following tasks:

+   - Line 58 creates a TimeData object to store the calculation's start and end times.
+   - Line 60 displays the Fibonacci number to be calculated.
+   - Line 61 stores the current time before method fibonacci is called.
+   - Line 62 calls method fibonacci to perform the calculation.
+   - Line 63 stores the current time after the call to fibonacci completes.
+   - Line 64 displays the result and the total time required for the calculation.
+   - Line 65 returns the TimeData object for use in method main.

# Performing Fibonacci Calculations Synchronously

Method main first demonstrates synchronous Fibonacci calculations. Line 26 calls startFibonacci (45) to initiate the fibonacci (45) calculation and store the TimeData object containing the calculation's start and end times. When this call completes, line 27 calls startFibonacci (44) to initiate the fibonacci (44) calculation and store its TimeData. Next, lines 28–29 pass both TimeData objects to method calculateTime (lines 89–103), which returns the total calculation time in seconds. Lines 30–31 display the total calculation time for the synchronous Fibonacci calculations.

# Performing Fibonacci Calculations Asynchronously

Lines 35–38 in main launch the asynchronous Fibonacci calculations in separate threads. CompletableFuture static method supplyAsync executes an asynchronous task that returns a value. The method receives as its argument an object that implements interface Supplier—in this case, we use lambdas with empty parameter lists to invoke startFibonacci (45) (line 36) and startFibonacci (44) (line 38). The compiler infers that supplyAsync returns a CompletableFuture<TimeData>—because method startFibonacci returns type TimeData. Class CompletableFuture also provides static method runAsync to execute an asynchronous task that does not return a result—this method receives a Runnable.

# Getting the Asynchronous Calculations' Results

Class CompletableFuture implements interface Future, so we can obtain the asynchronous tasks' results by calling Future method get (lines 41–42). These are blocking calls—they cause the main thread to wait until the asynchronous tasks complete and return their results. In our case, the results are TimeData objects. Once both tasks return, lines 43–44 pass both TimeData objects to method calculateTime (lines 89–103) to get the total calculation time in seconds. Then, lines 45–46 display the total calculation time for the asyn-