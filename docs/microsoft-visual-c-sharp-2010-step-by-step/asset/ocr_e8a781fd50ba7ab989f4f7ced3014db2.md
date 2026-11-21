independent machines operating in a factory. However, each clock exposes a pair of methods that enable you to start and stop the clock. When you start a clock, its display is updated every second with the time. When you stop a clock, the display is no longer updated. You will add functionality to the application that starts and stops the clocks by using delegates.

# Complete the World Clock application

+   1. Start Microsoft Visual Studio 2010 if it is not already running.

+   2. Open the clock project located in the \Microsoft Press\Visual CSharp Step By Step\ Chapter 17\Clock folder in your Documents folder.

+   3. On the Debug menu, click Start Without Debugging.

The project builds and runs. A form appears, displaying the local time as well as the times in London, New York, and Tokyo. The clock displays the current times as “00:00:00”.

+   4. Click Start to start the clocks.

Nothing happens. The Start method has not been written yet, and the Stop button is disabled by default. Your task is to implement the code behind these buttons.

+   5. Close the form, and return to the Visual Studio 2010 environment.

+   6. Examine the list of files in Solution Explorer. The project contains a number of files, including AmericanClock.cs, EuropeanClock.cs, JapaneseClock.cs, and LocalClock.cs. These files contain the classes that implement the different clocks. You don't need to be concerned with how these clocks work just yet (although you are welcome to examine the code). However, the key information that you need is the names of the methods that start and stop each type of clock. The following list summarizes them by clock type (they are all very similar):

+   AmericanClock. The start method is called StartAmericanClock, and the stop method is called StopAmericanClock. Neither method takes any parameters, and both methods have a void return type.

+   EuropeanClock. The start method is called StartEuropeanClock, and the stop method is called StopEuropeanClock. Neither method takes any parameters, and both methods have a void return type.

+   JapaneseClock. The start method is called StartJapaneseClock, and the stop method is called StopJapaneseClock. Neither method takes any parameters, and both methods have a void return type.

+   LocalClock. The start method is called StartLocalClock, and the stop method is called StopLocalClock. Neither method takes any parameters, and both methods have a void return type.