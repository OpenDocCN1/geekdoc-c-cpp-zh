+   5. In the Exception dialog, select View Details.

The QuickWatch dialog opens, in which you can view more details about the exception.

![](bbox=[0.215, 0.122, 0.663, 0.477])

> Tip Some exceptions are the result of other exceptions raised earlier. The exception reported by Visual Studio is just the final exception in this chain, but it’s usually the earlier exceptions that highlight the real cause of the problem. You can drill into these earlier exceptions by expanding the InnerException property in the View Detail dialog. Inner exceptions might have further inner exceptions, so you should keep digging down until you find an exception with the InnerException property set to null (as shown in the previous image). At this point, you have reached the initial exception, and this exception typically highlights the problem that you need to address.

+   6. Select Close in the QuickWatch dialog.

+   7. In Visual Studio, on the Debug menu, select Stop Debugging.

+   8. Display the code for the file MainPage.xaml.cs in the Code and Text Editor window, and locate the addValues method.