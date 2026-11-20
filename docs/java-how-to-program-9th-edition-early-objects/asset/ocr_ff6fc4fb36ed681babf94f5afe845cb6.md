```
19 // long-running code to be run in a worker thread
20 public Long doInBackground()
21 {
22 return nthFib = fibonacci( n );
23 } // end method doInBackground
24
25 // code to run on the event dispatch thread when doInBackground returns
26 protected void done()
27 {
28 try
29 {
30 // get the result of doInBackground and display it
31 resultLabel.setText( get().toString() );
32 } // end try
33 catch ( InterruptedException ex )
34 {
35 resultLabel.setText( "Interrupted while waiting for results." );
36 } // end catch
37 catch ( ExecutionException ex )
38 {
39 resultLabel.setText(
40 "Error encountered while performing calculation." );
41 } // end catch
42 } // end method done
43
44 // recursive method fibonacci; calculates nth Fibonacci number
45 public long fibonacci( long number )
46 {
47 if ( number == 0 || number == 1 )
48 return number;
49 else
50 return fibonacci( number - 1 ) + fibonacci( number - 2 );
51 } // end method fibonacci
52
53 } // end class BackgroundCalculator
```

Fig. 26.24 | SwingWorker subclass for calculating Fibonacci numbers in a background thread. (Part 2 of 2).

SwingWorker is a generic class. In line 8, the first type parameter is Long and the second is Object. The first type parameter indicates the type returned by the doInBackground method; the second indicates the type that’s passed between the publish and process methods to handle intermediate results. Since we do not use publish and process in this example, we simply use Object as the second type parameter. We discuss publish and process in Section 26.11.2.

A BackgroundCalculator object can be instantiated from a class that controls the GUI. A BackgroundCalculator maintains instance variables for an integer that represents a Fibonacci number to be calculated and a JLabel that displays the results of the calculation (lines 10–11). The BackgroundCalculator constructor (lines 14–18) initializes these instance variables with the arguments that are passed to the constructor.