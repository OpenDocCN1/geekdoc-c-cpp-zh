

## FindPrimes GUI

图 23.27 显示了应用程序的 GUI（在 FindPrimes.fxml 中定义），并标记了其 fx:id:s。此处仅指出关键元素以及你将在类 FindPrimesController（图 23.28）中看到的事件处理方法。有关完整布局详情，请在 Scene Builder 中打开 FindPrimes.fxml。GUI 的主布局是一个 BorderPane，在顶部和底部区域包含两个 ToolBar。控制器类定义了两个事件处理程序：

- getPrimesButtonPressed 在按下 Get Primes 按钮时被调用——这将启动工作线程来查找小于用户输入值的素数。
- cancelButtonPressed 在按下 Cancel 按钮时被调用——这将终止工作线程。

我们不显示 JavaFX Application 子类（位于 FindPrimes.java 中），因为它执行的任务与你之前看到的相同，即加载应用程序的 FXML GUI 并初始化控制器。

![](img/4280821619cd5e3c795c4b5e26f298e0_1077_0.png)

图 23.27 | 带有其 fx:id:s 的 FindPrimes GUI。

## 类 FindPrimesController

类 FindPrimesController（图 23.28）创建一个 ObservableList<Integer>（第 24–25 行）并将其绑定到应用程序的 primesListView（第 30 行）。控制器还为 Get Primes 和 Cancel 按钮提供事件处理程序。

```java
// Fig. 23.28: FindPrimesController.java
// Displaying prime numbers as they're calculated; updating a ProgressBar
import java.util.concurrent.Executors;
import java.util.concurrent.ExecutorService;
import javafx.collections.FXCollections;
import javafx.collections.ObservableList;
import javafx.event.ActionEvent;
import javafx.fxml.FXML;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.control.ListView;
import javafx.scene.control.ProgressBar;
import javafx.scene.control.TextField;

public class FindPrimesController {
    @FXML private TextField inputTextField;
    @FXML private Button getPrimesButton;
    @FXML private ListView<Integer> primesListView;
    @FXML private Button cancelButton;
    @FXML private ProgressBar progressBar;
    @FXML private Label statusLabel;

    // stores the list of primes received from PrimeCalculatorTask
    private ObservableList<Integer> primes =
    FXCollections.observableArrayList();
    private PrimeCalculatorTask task; // finds prime numbers

    // binds primesListView's items to the ObservableList primes
    public void initialize() {
        primesListView.setItems(primes);
    }

    // start calculating primes in the background
    @FXML
    void getPrimesButtonPressed(ActionEvent event) {
        primes.clear();

        // get int value to calculate
        try {
            int input = Integer.parseInt(inputTextField.getText());
            task = new PrimeCalculatorTask(input); // create task

            // display task's messages in statusLabel
            statusLabel.textProperty().bind(task.messageProperty());

            // update progressBar based on task's progressProperty
            progressBar.progressProperty().bind(task.progressProperty());

            // store intermediate results in the ObservableList primes
            task.valueProperty().addListener(
            (observable, oldValue, newValue) -> {
                if (newValue != 0) { // task returns 0 when it terminates
                    primes.add(newValue);
                    primesListView.scrollTo(
                    primesListView.getItems().size());
                }
            });

            // when task begins,
            // disable getPrimesButton and enable cancelButton
            task.setOnRunning((succeededEvent) -> {
                getPrimesButton.setDisable(true);
                cancelButton.setDisable(false);
            });

            // when task completes successfully,
            // enable getPrimesButton and disable cancelButton
            task.setOnSucceeded((succeededEvent) -> {
                getPrimesButton.setDisable(false);
                cancelButton.setDisable(true);
            });

            // create ExecutorService to manage threads
            ExecutorService executorService =
                Executors.newFixedThreadPool(1);
            executorService.execute(task); // start the task
            executorService.shutdown();
        }
        catch (NumberFormatException e) {
            inputTextField.setText("Enter an integer");
            inputTextField.selectAll();
            inputTextField.requestFocus();
        }
    }

    // cancel task when user presses Cancel Button
    @FXML
    void cancelButtonPressed(ActionEvent event) {
        if (task != null) {
            task.cancel(); // terminate the task
            getPrimesButton.setDisable(false);
            cancelButton.setDisable(true);
        }
    }
}
```

图 23.28 | 在计算素数时显示素数并更新进度条。（第 1 部分，共 4 部分）。

图 23.28 | 在计算素数时显示素数并更新进度条。（第 3 部分，共 4 部分）。

图 23.28 | 在计算素数时显示素数并更新进度条。（第 4 部分，共 4 部分）。

## 方法 getPrimesButtonPressed

当用户按下 Get Primes 按钮时，方法 getPrimesButtonPressed 创建一个 PrimeCalculatorTask（第 41 行），然后配置各种属性绑定和事件监听器：

- 第 44 行将 statusLabel 的文本属性绑定到任务的消息属性，以便在找到新素数时自动更新 statusLabel。
- 第 47 行将 progressBar 的进度属性绑定到任务的进度属性，以便按完成百分比自动更新 progressBar。
- 第 50–57 行注册一个 ChangeListener（使用 lambda），每当任务的值属性更改时都会调用它。如果属性的 newValue 不为 0（表示任务已终止），则第 53 行将 newValue 添加到名为 primes 的 ObservableList<Integer> 中——请回顾，此列表已绑定到 primesListView，用于显示列表的元素。接下来，第 54–55 行将 ListView 滚动到其最后一个元素，以便用户可以看到正在显示的新值。
- 第 61–71 行为任务的运行和成功状态更改注册监听器。我们使用这些监听器根据任务的状态启用和禁用应用程序的按钮。
- 第 74–77 行在单独的线程中启动任务。

## 方法 cancelButtonPressed

当用户按下 Cancel 按钮时，方法 cancelButtonPressed 调用 PrimeCalculatorTask 继承的 cancel 方法（第 90 行）来终止任务，然后启用 getPrimesButton 并禁用 cancelButton。

## 23.12 使用 Java SE 8 日期/时间 API 进行 sort/parallelSort 计时

在第 7.15 节中，我们使用了类 Arrays 的静态方法 sort 对数组进行排序，并介绍了静态方法 parallelSort，以便在多核系统上更高效地对大型数组进行排序。图 23.29 同时使用这两种方法对 100,000,000 个元素的随机 int 值数组进行排序，以便我们可以演示 parallelSort 在多核系统上相对于 sort 的性能改进（我们在四核系统上运行了此示例）。4

```java
// Fig. 23.29: SortComparison.java
// Comparing performance of Arrays methods sort and parallelSort.
import java.time.Duration;
import java.time.Instant;
import java.text.NumberFormat;
import java.util.Arrays;
import java.util.Random;

public class SortComparison {
   public static void main(String[] args) {
      Random random = new Random();

      // create array of random ints, then copy it
      int[] array1 = random.ints(100_000_000).toArray();
      int[] array2 = array1.clone();

      // time the sorting of array1 with Arrays method sort
      System.out.println("Starting sort:");
      Instant sortStart = Instant.now();
      Arrays.sort(array1);
      Instant sortEnd = Instant.now();

      // display timing results
      long sortTime = Duration.between(sortStart, sortEnd).toMillis();
      System.out.printf("Total time in milliseconds: %d%n%n", sortTime);

      // time the sorting of array2 with Arrays method parallelSort
      System.out.println("Starting parallelSort:");
      Instant parallelSortStart = Instant.now();
      Arrays.parallelSort(array2);
      Instant parallelSortEnd = Instant.now();

      // display timing results
      long parallelSortTime =
         Duration.between(parallelSortStart, parallelSortEnd).toMillis();
      System.out.printf("Total time in milliseconds: %d%n%n",
         parallelSortTime);

      // display time difference as a percentage
      String percentage = NumberFormat.getPercentInstance().format(
         (double) (sortTime - parallelSortTime) / parallelSortTime);
      System.out.printf("sort took %s more time than parallelSort%n",
         percentage);
   }
}
```

图 23.29 | 比较 Arrays 方法 sort 和 parallelSort 的性能。（第 1 部分，共 2 部分。）

4. 在本示例中，为创建 100,000,000 个元素的数组，我们使用了 Random 而不是 SecureRandom，因为 Random 执行速度快得多。

