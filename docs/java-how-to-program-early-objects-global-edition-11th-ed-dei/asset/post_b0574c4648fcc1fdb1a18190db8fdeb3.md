
separate thread. Class Task also provides methods that are guaranteed to update its properties in the JavaFX application thread—as you’ll see, this enables programs to bind a Task’s properties to GUI controls for automatic updating. Once a Task completes, it can’t be restarted—performing the Task again requires a new Task object. We’ll demonstrate Tasks in the next two examples.

- Class ScheduledService is a Worker implementation that creates and manages a Task. Unlike a Task, a ScheduledService can be reset and restarted. It also can be configured to automatically restart both after successful completion and if it fails due to an exception.

## 23.11.1 Performing Computations in a Worker Thread: Fibonacci Numbers

In the next example, the user enters a number n and the program gets the nth Fibonacci number, which we calculate using the recursive algorithm discussed in Section 18.5. Since the algorithm is time consuming for large values, we use a Task object to perform the recursive calculation in a worker thread. The GUI also provides a separate set of components that displays the next Fibonacci number in the sequence with each click of a Button. This set of components performs its short computation directly in the event dispatch thread. The program is capable of producing up to the 92nd Fibonacci number—subsequent values are outside the range that can be represented by a long. Recall that you can use class BigInteger to represent arbitrarily large integer values.

### Creating a Task

Class FibonacciTask (Fig. 23.23) extends Task<Long> (line 5) to perform the recursive Fibonacci calculation in a worker thread. The instance variable n (line 6) represents the Fibonacci number to calculate. Overridden Task method call() (lines 14–20) computes the nth Fibonacci number and returns the result. The Task’s type parameter Long (line 5) determines call()’s return type (line 15). Inherited Task method updateMessage (called in lines 16 and 18) updates the Task’s message property in the JavaFX application thread. As you’ll see in Fig. 23.25, this enables us to bind JavaFX controls to FibonacciTask’s message property to display messages while the task is executing.

```java
// Fig. 23.23: FibonacciTask.java
// Task subclass for calculating Fibonacci numbers in the background
import javafx.concurrent.Task;

public class FibonacciTask extends Task<Long> {
   private final int n; // Fibonacci number to calculate

   // constructor
   public FibonacciTask(int n) {
      this.n = n;
   }

   // long-running code to be run in a worker thread
   @Override
   protected Long call() {
       updateMessage("Calculating...");
       long result = fibonacci(n);
       updateMessage("Done calculating.");
       return result;
   }

   // recursive method fibonacci; calculates nth Fibonacci number
   public long fibonacci(long number) {
       if (number == 0 || number == 1) {
           return number;
       } else {
           return fibonacci(number - 1) + fibonacci(number - 2);
       }
   }
}
```

Fig. 23.23 | Task subclass for calculating Fibonacci numbers in the background.

When the worker thread enters the running state, FibonacciTask's call() method begins executing. First, line 16 calls the inherited updateMessage method to update the FibonacciTask's message property, indicating that the task is calculating. Next, line 17 invokes recursive method fibonacci (lines 23–30) with instance variable n's value as the argument. When fibonacci returns, line 18 updates FibonacciTask's message property again to indicate that the calculation completed, then line 19 returns the result to the JavaFX application thread.

### FibonacciNumbers GUI

Figure 23.24 shows the app's GUI (defined in FibonacciNumbers.fxml) labeled with its fields. Here we point out only the key elements and the event-handling methods you'll see in class FibonacciNumbersController (Fig. 23.25). For the complete layout details, open FibonacciNumbers.fxml in Scene Builder. The GUI's primary layout is a VBox containing two titledPanes. The controller class defines two event handlers:

- **goButtonPressed** is called when the Go Button is pressed—this launches the worker thread to calculate a Fibonacci number recursively.
- **nextNumberButtonPressed** is called when the Next Number Button is pressed—this calculates the next Fibonacci number in the sequence. Initially the app displays the Fibonacci of 0 (which is 0).

We do not show the JavaFX Application subclass (located in FibonacciNumbers.java), because it performs the same tasks you've seen previously to load the app's FXML GUI and initialize the controller.

### Class FibonacciNumbersController

Class FibonacciNumbersController (Fig. 23.25) displays a window containing two sets of controls:

![](img/4280821619cd5e3c795c4b5e26f298e0_1071_0.png)

Fig. 23.24 | FibonacciNumbers GUI with its fx:id:s.

- The **With FibonacciTask** TitledPane provides controls that enable the user to enter a Fibonacci number to calculate and launch a FibonacciTask in a worker thread. Labels in this TitledPane display the FibonacciTask's message property value as it's updated and the final result of the FibonacciTask once it's available.
- The **Without FibonacciTask** TitledPane provides the **Next Number** Button that enables the user to calculate the next Fibonacci number in sequence. Labels in this TitledPane display which Fibonacci number is being calculated (that is, "Fibonacci of n") and the corresponding Fibonacci value.

Instance variables n1 and n2 (lines 20–21) contain the previous two Fibonacci numbers in the sequence and are initialized to 0 and 1, respectively. Instance variable number (initialized to 1 in line 22) keeps track of which Fibonacci value will be calculated and displayed next when the user clicks the **Next Number** Button—so the first time this button is clicked, the Fibonacci of 1 is displayed.

```java
1 // Fig. 23.25: FibonacciNumbersController.java
2 // Using a Task to perform a long calculation
3 // import the JavaFX application thread.
4 import java.util.concurrent.Executors;
5 import java.util.concurrent.ExecutorService;
6 import javafx.event.ActionEvent;
7 import javafx.fxml.FXML;
8 import javafx.scene.control.Button;
9 import javafx.scene.control.Label;
10 import javafx.scene.control.TextField;
11 import javafx.scene.control.TextField;
12 public class FibonacciNumbersController {
13 @FXML private TextField numberTextField;
14 @FXML private Button goButton;
15 @FXML private Label messageLabel;
16 @FXML private Label fibonacciLabel;
17 @FXML private Label nthLabel;
18 @FXML private Label nthFibonacciLabel;
```

Fig. 23.25 | Using a Task to perform a long calculation outside the JavaFX application thread. (Part 1 of 3.)

```java
private long n1 = 0; // initialize with Fibonacci of 0
private long n2 = 1; // initialize with Fibonacci of 1
private int number; // current Fibonacci number to display

// starts FibonacciTask to calculate in background
@FXML
void goButtonPressed(ActionEvent event) {
   try {
      int input = Integer.parseInt(numberTextField.getText());

      // create, configure and launch FibonacciTask
      FibonacciTask task = new FibonacciTask(input);

      // display task's messages in messageLabel
      messageLabel.textProperty().bind(task.messageProperty());

      // clear FibonacciLabel when task starts
      task.setOnRunning((event) -> {
         goButton.setDisable(true);
         fibonacciLabel.setText("");
      });

      // set fibonacciLabel when task completes successfully
      task.setOnSucceeded((event) -> {
         fibonacciLabel.setText(task.getValue().toString());
         goButton.setDisable(false);
      });

      // create ExecutorService to manage threads
      ExecutorService executorService =
         Executors.newFixedThreadPool(1); // pool of one thread
      executorService.execute(task); // start the task
      executorService.shutdown();
   }
   catch (NumberFormatException e) {
      numberTextField.setText("Enter an integer");
      numberTextField.selectAll();
      numberTextField.requestFocus();
   }
}

// calculates next Fibonacci value
@FXML
void nextNumberButtonPressed(ActionEvent event) {
   // display the next Fibonacci number
   nthLabel.setText("Fibonacci of " + number + ": ");
   nthFibonacciLabel.setText(String.valueOf(n2));
   long temp = n1 + n2;
   n1 = n2;
}
```

Fig. 23.25 Using a Task to perform a long calculation outside the JavaFX application thread. (Part 2 of 3.)
