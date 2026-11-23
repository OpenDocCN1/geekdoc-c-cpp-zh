
useful tools available with Visual Studio 2012 that can help you analyze and proactively troubleshoot your application. This section looks at some of these Visual Studio analysis tools.

## Sequence Diagram

To better understand a single method, you can create a sequence diagram from the method. Sequence diagrams can be created directly from within the editor by clicking a method name and selecting the context menu Generate Sequence Diagram. Within the dialog to create the sequence diagram, you can specify the call depth for the analysis; whether you want to include calls from the current project, the solution, or the solution and external references; and whether calls to properties and System objects should be excluded.

The sample diagram shown in Figure 17-45 is created from the WPF Calculator project created in the Managed Extensibility Framework sample in Chapter 30. It illustrates the sequence diagram of the method OnCalculate. Here, you can see that OnCalculate is an instance method in the MainWindow. At first, a condition is checked that verifies the length of currentOperands, and only continues if the value is 2. If this is successful, InvokeCalculatorAsync is invoked on the CalculatorManager class. The CalculatorManager class invokes the Run method of the Task type, and a deferred call started from the Run method invokes the Operate method on some object that implements the ICalculator interface.

![](img/9fdff676649c44eb6299d9627f96c2c3_512_0.png)

FIGURE 17-45

## Profiler

To analyze a complete run of the application, you can use the profiler. This performance tool enables you to find what methods are called how often, how much time is spent in what methods, how much memory is used, and much more. An easy way to start using profiling is to open the Performance Wizard by selecting Analyze ➤ Launch Performance Wizard. Figure 17-46 shows the different profiling methods available. The first option, which has the least overhead, is CPU sampling. Using this option, performance information is sampled after specific time intervals. You don’t see all method calls invoked, in particular if they are running just for a short time. Again, the advantage of this option is low overhead. When running a profiling session, you must always be aware that you’re monitoring not only the performance of the application, but the performance of the entire data. You should not only analyze at one point in time of the data leaks the outgoing connections getting the data out. .NET provides tools that allow you to identify the data leaks and provides information about what type of objects need how much memory. Resource contention data helps with the analysis of threads, enabling you to easily identify whether different threads block each other.

![](img/9fdff676649c44eb6299d9627f96c2c3_513_0.png)

FIGURE 17-46

After configuring the options in the Performance Explorer, you can immediately start the application and run profiling after exiting the wizard. You can also change some options afterward by modifying the properties of a profiling setting. Using these settings, you can decide to add memory profiling with an instrumentation session, and add CPU counters and Windows counters to the profiling session to see this information in conjunction with the other profiled data.

Figure 17-47 shows the summary screen of a profiling session. Here you can see CPU usage by the application, a hot path indicating which functions are taking the most time, and a sorted list of the functions that have used the most CPU time.

![](img/9fdff676649c44eb6299d9627f96c2c3_513_1.png)

FIGURE 17-47

The profiler has many more screens, too many to show here. One view is a function view that you can sort based on the number of calls made to the function, or the elapsed inclusive and exclusive times used by the function. This information can help you identify methods deserving of another look in terms of performance, while others might not be worthwhile because they are not called very often or they do not take an inordinate amount of time.

Clicking within a function, you can invoke details about it, as shown in Figure 17-48. This enables you to see which functions are called and immediately step into the source code. The Caller/Callee view also provides information about what functions have been called by what function.

![](img/9fdff676649c44eb6299d9627f96c2c3_514_0.png)

FIGURE 17-48

Profiling is available with Visual Studio Professional Edition. Using the Premium Edition, you can configure tier interaction profiling that enables you to view the SQL statements generated and the time spent on ADO.NET queries, as well as information on ASP.NET pages.

## Concurrency Visualizer

The Concurrency Visualizer helps you to analyze threading issues with applications. Running this analyzer tool provides a summary screen like the one shown in Figure 17-49. Here, you can compare the amount of CPU needed by a application with overall system performance. You can also switch to a Threads view that displays information about all the running application threads and what state they were in over time. Switching to the Cores view displays information about how many cores have been used. If your application just makes use of one CPU core and it is busy all the time, adding some parallelism features might improve performance by making use of more cores. You might see that different threads are active over time but only one thread is active at any given point in time. In that case, you should probably change your locking behavior. You can also see if threads are working on I/O. If the I/O rate is high with multiple threads, the disk might be the bottleneck and threads just wait on each other to complete I/O. This behavior might warrant reducing the number of threads doing I/O, or using an SSD drive. Clearly, these analysis tools provide a great deal of useful information.

![](img/9fdff676649c44eb6299d9627f96c2c3_515_0.png)

FIGURE 17-49

## Code Analysis

You can verify the code with code analysis rules. Static code analysis is available with the Professional Edition of Visual Studio 2012. Clicking the properties of a project, you can see the Code Analysis tab, where you can select and edit a set of code analysis rules that should be run upon building the project, or with a separate start of Run Code Analysis. A single rule set can be configured as shown in Figure 17-50. With the rule set you can also specify whether the rule should result in a warning or an error.

![](img/9fdff676649c44eb6299d9627f96c2c3_515_1.png)

FIGURE 17-50

Before running the code analysis, you should define the rules that apply. Microsoft defines various rule sets for predefined rules, such as Microsoft Managed Recommended Rules or Microsoft Extended Design Guideline Rules. You can create your own rule set, or define the rule set to use. Even when applying a rule set, you might not agree with some of the rules, which is fine. You can configure the rule set to exclude that rule and/or add custom rules that fit your needs. You can also suppress rules, either on a per-project basis or just with classes or methods where the rule applies. For example, suppose one rule specifies that the spelling of Wrox should match what is used in the namespace. The spell-checking that is used by Visual Studio does not ignore “Wrox.” However, this term should be allowed as a namespace name. To maintain the namespace for this term, you can ignore the rule. When the error comes up with the analysis window, the error message can be selected to be suppressed. Suppression, either with an attribute is added to the identifier where the error occurred or the rule is suppressed globally with the application in GlobalSuppressions.cs:

```
[assembly: System.Diagnostics.CodeAnalysis.SuppressMessage("Microsoft.Naming",
"CA1704:IdentifiersShouldBeSpelledCorrectly", MessageId = "Wrox",
Scope = "namespace", Target = "Wrox.ProCSharp.MEF")]
```

## Code Metrics

Checking code metrics provides information about how maintainable the code is. The code metrics shown in Figure 17-51 display a maintainability index for the complete namespace Wrox.ProCSharp.MEF of 82, and includes details about every class and method. These ratings are color-coded: A red rating, in the range of 0 to 9, means low maintainability; a yellow rating, in the range of 10 to 19, means moderate maintainability; and a green rating, in the range of 20 to 100, means high maintainability. The cyclomatic complexity provides feedback about the different code paths. More code paths means more unit tests are required to go through every option. The depth of inheritance reflects the hierarchy of the types. The greater the number of base classes, the harder it is to find the one to which a field belongs. The value for class coupling indicates how tightly types are coupled, e.g., used with parameters or locals. More coupling means more complexity in terms of maintaining the code.

![](img/9fdff676649c44eb6299d9627f96c2c3_516_0.png)

FIGURE 17-51

## UNIT TESTS

Writing unit tests helps with code maintenance. For example, when performing a code update, you want to be confident that the update won’t break something else. Having automatic unit tests in place helps to ensure that all functionality is retained after code changes are made. Visual Studio 2012 offers a robust unit testing framework.
