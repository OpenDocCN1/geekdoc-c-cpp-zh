+   6. On the .NET tab, click System.Configuration (see Figure 3-1).

# Figure 3-1 Selecting System.Configuration

![](bbox=[0.27, 0.09, 0.85, 0.46])

+   7. Add the following using directive to the code:
+   using System.Configuration;

+   8. Build the project. You'll notice that an AppConfig.exe.config file is created in the project's output folder. This file, by default, contains the application settings specified in the app.config file.

+   9. Set the project as the startup project by clicking Debug > Start Without Debugging (or by pressing Ctrl+F5).

+   10. You'll see that the following messages are displayed in a command Window:

```
LogFile: c:\logs\App.log
AdminEmail: admin@microsoft.com
connection string:
server=ProdServer;database=northwind;Integrated Security=SSPI
;Persist Security Info=False
```

+   11. Close the command window. Directly modify the AppConfig.exe.config file and change the LogFile value to "d:\logs\newLog.log".

+   12. Run the AppConfig.exe without building the program. You'll notice that the modified value of LogFile is displayed in the console window.

In this exercise, you used the ConfigurationManager class to access the settings from the application configuration file. The ConfigurationManager class provides two properties. The AppSettings property gets the data from the appSettings section of the configuration file. The ConnectionStrings property gets the data from the connectionStrings section of the configuration file.