
```java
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

### Software Engineering Observation 26.4

Any GUI components that will be manipulated by SwingWorker methods, such as components that will be updated from methods process or done, should be passed to the SwingWorker subclass's constructor and stored in the subclass object. This gives these methods access to the GUI components they'll manipulate.

When method execute is called on a BackgroundCalculator object, the object is scheduled for execution in a worker thread. Method doInBackground is called from the worker thread and invokes the fibonacci method (lines 46–52), passing instance variable n as an argument (line 23). Method fibonacci uses recursion to compute the Fibonacci of n. When fibonacci returns, method doInBackground returns the result.

After doInBackground returns, method done is called from the event dispatch thread. This method attempts to set the result JLabel to the return value of doInBackground by calling method get to retrieve this result value (line 32). Method get waits for the result to be ready if necessary, but since we call it from method done, the computation will be complete before get is called. Lines 34–37 catch InterruptedException if the current thread is interrupted while waiting for get to return. This exception will not occur in this example since the calculation will have already completed by the time get is called. Lines 38–42 catch ExecutionException, which is thrown if an exception occurs during the computation.

## Class FibonacciNumbers

Class FibonacciNumbers (Fig. 26.25) displays a window containing two sets of GUI components—one set to compute a Fibonacci number in a worker thread and another to get the next Fibonacci number in response to the user's clicking a JButton. The constructor (lines 38–109) places these components in separate titled JPanels. Lines 46–47 and 78–79 add two JLabels, a JTextField and a JButton to the workerPanel to allow the user to enter an integer whose Fibonacci number will be calculated by the BackgroundCalculator. Lines 84–85 and 103 add two JLabels and a JButton to the event dispatch thread panel to allow the user to get the next Fibonacci number in the sequence. Instance variables n1 and n2 contain the previous two Fibonacci numbers in the sequence and are initialized to 0 and 1, respectively (lines 29–30). Instance variable count stores the most recently computed sequence number and is initialized to 1 (line 31). The two JLabels display count and n2 initially, so that the user will see the text Fibonacci of 1: 1 in the eventThreadPanel when the GUI starts.

```java
// Fig. 26.25: FibonacciNumbers.java
// Using SwingWorker to perform a long calculation with
// results displayed in a GUI.

import java.awt.GridLayout;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JPanel;
```

Fig. 26.25 Using SwingWorker to perform a long calculation with results displayed in a GUI. (Part 1 of 4.)

```java
import javax.swing.JLabel;
import javax.swing.JTextField;
import javax.swing.border.TitledBorder;
import javax.swing.border.LineBorder;
import java.awt.Color;
import java.util.concurrent.ExecutionException;

public class FibonacciNumbers extends JFrame
{
// components for calculating the Fibonacci of a user-entered number
   private final JPanel workerPanel =
      new JPanel( new GridLayout( 2, 2, 5, 5 ) );

   private final JTextField numberJTextField = new JTextField();
   private final JButton goButton = new JButton( "Go" );
   private final JLabel fibonacciJLabel = new JLabel();

// components and variables for getting the next Fibonacci number
   private final JPanel eventThreadPanel =
      new JPanel( new GridLayout( 2, 2, 5, 5 ) );

   private long n1 = 0; // initialize with first Fibonacci number
   private long n2 = 1; // initialize with second Fibonacci number
   private int count = 1; // current Fibonacci number to display

   private final JLabel n1Label = new JLabel( "Fibonacci of 1: " );
   private final JLabel nFibonacciJLabel =
      new JLabel( String.valueOf( n2 ) );

   private final JButton nextNumberJButton = new JButton( "Next Number" );

// constructor
   public FibonacciNumbers()
   {
      super( "Fibonacci Numbers" );

      setLayout( new GridLayout( 2, 1, 10, 10 ) );

      // add GUI components to the SwingWorker panel
      workerPanel.setBorder( new TitledBorder(
         new LineBorder( Color.BLACK ), "with SwingWorker" ) );
      workerPanel.add( new JLabel( "Get Fibonacci of:" ) );
      workerPanel.add( numberJTextField );
      goButton.addActionListener(
         new ActionListener()
         {
            public void actionPerformed( ActionEvent event )
            {
               int n;

               try
               {
                  // retrieve user's input as an integer
                  n = Integer.parseInt( numberJTextField.getText() );
               } // end try
               catch ( NumberFormatException ex )
               {
                  // display an error message if the user did not
                  // enter an integer
                  fibonacciJLabel.setText( "Enter an integer." );
                  return;
               } // end catch

               // indicate that the calculation has begun
               fibonacciJLabel.setText( "Calculating..." );

               // create a task to perform calculation in background
               BackgroundCalculator task =
               new BackgroundCalculator( n, fibonacciJLabel );
               task.execute(); // execute the task
            } // end method actionPerformed

         } // end anonymous inner class
      ); // end call to addActionListener
      workerPanel.add( goButton );
      workerPanel.add( fibonacciJLabel );

      // add GUI components to the event-dispatching thread panel
      eventThreadPanel.setBorder( new TitledBorder(
      new LineBorder( Color.BLACK ), "Without SwingWorker" ) );
      eventThreadPanel.add( n1Label );
      eventThreadPanel.add( nFibonacciJLabel );
      nextNumberJButton.addActionListener(
      new ActionListener() {
      public void actionPerformed( ActionEvent event )
      {
         // calculate the Fibonacci number after n2
         long temp = n1 + n2;
         n1 = n2;
         n2 = temp;
         ++count;

         // display the next Fibonacci number
         n1Label.setText( "Fibonacci of " + count + ": " );
         nFibonacciJLabel.setText( String.valueOf( n2 ) );
      } // end method actionPerformed
      } // end anonymous inner class
      ); // end call to addActionListener
      eventThreadPanel.add( nextNumberJButton );

      add( workerPanel );
      add( eventThreadPanel );
      setSize( 275, 200 );
      setVisible( true );
   } // end constructor

   // main method begins program execution
   public static void main( String[] args )
   {
```
