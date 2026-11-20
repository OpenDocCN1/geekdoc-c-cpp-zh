

```
n2 = temp;
++number;
}
}
```

### a) 在后台开始计算斐波那契数列第45项

![](img/4280821619cd5e3c795c4b5e26f298e0_1073_0.png)

### b) 在斐波那契数列第45项继续计算的同时计算其他斐波那契数值

![](img/4280821619cd5e3c795c4b5e26f298e0_1073_1.png)

### c) 斐波那契数列第45项计算完成

![](img/4280821619cd5e3c795c4b5e26f298e0_1073_2.png)

## 图 23.25 | 在JavaFX应用程序线程之外使用Task执行长时间计算。（第3部分，共3部分。）

## 方法 goButtonPressed

当用户单击Go按钮时，方法goButtonPressed（第25–60行）执行。第29行获取numberTextField中输入的值，并尝试将其解析为整数。如果失败，第56–58行提示用户输入整数，选中numberTextField中的文本，并将焦点交给numberTextField，以便用户可以立即在numberTextField中输入新值。

第32行创建一个新的FibonacciTask对象，将用户输入的值传递给构造函数。第35行将messageLabel的text属性（一个StringProperty）绑定到FibonacciTask的message属性（一个ReadOnlyStringProperty）—当FibonacciTask更新此属性时，messageLabel显示新值。

所有Worker都会经历各种状态。类Task—Worker的一个实现—使您可以为其中几种状态注册监听器：

- 第38–41行使用Task方法setOnRunning注册一个监听器（实现为lambda表达式），当Task进入运行状态时调用该监听器—即，当Task已被分配处理器并开始执行其call方法时。在此情况下，我们禁用goButton，以便用户在当前任务完成之前无法启动另一个Fibonacci-Task，然后我们清除fibonacciLabel（以便在新的FibonacciTask开始时不显示旧结果）。

- 第44–47行使用Task方法setOnSucceeded注册一个监听器（实现为lambda表达式），当Task进入成功状态时调用该监听器—即，当Task成功运行至完成时。在此情况下，我们调用Task的getValue方法（来自接口Worker）以获取结果，将其转换为String，然后在FibonacciLabel中显示。然后我们启用goButton，以便用户可以启动一个新的FibonacciTask。

您还可以为Task的canceled、failed和scheduled状态注册监听器。

最后，第50–53行使用ExecutorService启动FibonacciTask（第52行），这将其安排在单独的工作线程中执行。方法execute不会等待FibonacciTask执行完成。它立即返回，允许GUI在执行计算的同时继续处理其他事件。

## 方法 nextNumberButtonPressed

如果用户单击Next Number按钮，方法nextNumberButtonPressed（第63–72行）执行。第66–67行更新nthLabel以显示正在显示哪个斐波那契数，然后更新nthFibonacciLabel以显示n的值。接下来，第68–71行将存储在n1和n2中的前两个斐波那契数相加，以确定序列中的下一个数字（将在下一次调用nextNumberButtonPressed时显示），更新n1和n2到它们的新值并递增number。

这些计算的代码位于方法nextNumberButtonPressed中，因此它们在JavaFX应用程序线程上执行。在此线程中处理此类短计算不会导致GUI变得无响应，就像使用递归算法计算大数的斐波那契数一样。由于较长的斐波那契计算在单独的工作线程中执行，因此在递归计算仍在进行时，可以单击Next Number按钮来获取下一个斐波那契数。

## 23.11.2 处理中间结果：埃拉托斯特尼筛法

类Task提供了额外的方法和属性，使您能够在Task继续在工作线程中执行时，使用Task的中间结果更新GUI。下一个示例使用以下Task方法和属性：

- 方法updateProgress更新Task的progress属性，该属性表示完成百分比。

- 方法updateValue更新Task的value属性，该属性保存每个中间值。

与updateMessage一样，updateProgress和updateValue保证在JavaFX应用程序线程中更新相应的属性。

## 用于查找素数的Task

图23.26介绍了类PrimeCalculatorTask，它扩展Task<Integer>以在工作线程中计算前n个素数。如您将在FindPrimesControlIter（图23.28）中看到，我们将把此Task的progress属性绑定到ProgressBar控件，以便应用程序可以提供已完成任务部分的可视指示。

控制器还为value属性的变化注册了一个监听器—我们将把每个素数值存储在绑定到ListView的ObservableList中。

```
// Fig. 23.26: PrimeCalculatorTask.java
// Calculates the first n primes, publishing them as they are found.
import java.util.Arrays;
import javafx.concurrent.Task;

public class PrimeCalculatorTask extends Task<Integer> {
private final boolean[] primes; // boolean array for finding primes

// constructor
public PrimeCalculatorTask(int max) {
primes = new boolean[max];
Arrays.fill(primes, true); // initialize all primes elements to true
}

// long-running code to be run in a worker thread
@Override
protected Integer call() {
int count = 0; // the number of primes found

// starting at index 2 (the first prime number), cycle through and
// set to false elements with indices that are multiples of i
for (int i = 2; i < primes.length; ++i) {
if (isCancelled()) { // if calculation has
updateMessage("Cancelled");
return 0;
}
else {
try {
Thread.sleep(10); // slow the thread
}
catch (InterruptedException ex) {
updateMessage("Interrupted");
return 0;
}
}
updateProgress(i + 1, primes.length);

if (primes[i]) { // i is prime
++count;
updateMessage(String.format("Found %d primes", count));
updateValue(i); // intermediate result

// eliminate multiples of i
for (int j = i + i; j < primes.length; j += i) {
primes[j] = false; // i is not prime
}
}
}
}
return 0;
}
}
```

## 图 23.26 | 计算前n个素数，并在找到时发布。（第2部分，共2部分。）

## 构造函数

构造函数（第10–13行）接收一个整数，指示要查找的素数的上限，创建布尔数组primes并将其元素初始化为true。

## 埃拉托斯特尼筛法

PrimeCalculatorTask使用primes数组和埃拉托斯特尼筛法算法（在练习7.27中描述）来查找小于max的所有素数。埃拉托斯特尼筛法获取一组整数，并从第一个素数开始，筛选出该素数的所有倍数。然后它移动到下一个素数，即下一个尚未被筛选出的数字，并消除其所有倍数。它继续直到列表末尾，所有非素数都已被筛选出。从算法角度，我们从布尔数组的元素2开始，将对应于2的所有倍数的值的单元格设置为false，以指示它们能被2整除，因此不是素数。然后我们移动到下一个数组元素，检查它是否为true，如果是，则将其所有倍数设置为false，以指示它们能被当前索引整除。以这种方式遍历整个数组后，所有包含true的索引都是素数，因为它们没有除数。

## 重写的Task方法call

在方法call（第16–52行）中，循环（第22–49行）的控制变量i表示实现埃拉托斯特尼筛法的当前索引。第23行调用继承的Task方法isCancelled，以确定用户是否单击了Cancel按钮。如果是，第24行更新Task的message属性，然后第25行返回0以立即终止Task。

如果计算未被取消，第29行将当前执行的线程休眠10毫秒。我们稍后将讨论这样做的原因。第36行调用Task的updateProgress方法，以在JavaFX应用程序线程中更新progress属性。完成百分比通过将方法的第一个参数除以第二个参数来确定。

接下来，第38行测试当前primes元素是否为true（即是否为素数）。如果是，第39行递增迄今找到的素数计数，第40行使用包含计数的String更新Task的message属性。然后，第41行将索引i传递给方法updateValue，该方法在JavaFX应用程序线程中更新Task的value属性—如您将在控制器中看到，我们处理此中间结果并在GUI中显示它。当整个数组遍历完毕后，第51行返回0，我们在控制器中忽略它，因为它不是素数。

由于计算进展迅速，频繁发布值，更新可能会在JavaFX应用程序线程上堆积，导致它忽略一些更新。这就是为什么出于演示目的，我们在循环的每次迭代期间将工作线程休眠10毫秒。计算被减慢到足以让JavaFX应用程序线程跟上更新，并使GUI保持响应。

