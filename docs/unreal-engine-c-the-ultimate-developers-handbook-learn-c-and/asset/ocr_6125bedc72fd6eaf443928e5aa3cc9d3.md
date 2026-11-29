+   • Verbose : Logs with Verbose verbosity are printed to log files, but not the console. You will still see these in the Output Log .

+   • VeryVerbose : Logs with VeryVerbose verbosity are printed to log files, but not the console. You will still see these in the Output Log . These are used for logging more detailed information and typically they spam the output.

Thus far, we have only used the Warning verbosity level with the LogTemp Log Type. With yellow output text, the log messages are easy to spot among the gray text of the majority of the logging done in the Output Log . We can, however, choose any of the above verbosity levels for our Logs. The LogTemp Log Type will not print while using the Verbose or VeryVerbose Verbosity Levels, because these are higher Verbosity Levels than what the LogTemp type is set to. Keep in mind that using Fatal will cause a crash!

We can experiment with the Verbosity Levels by creating our own custom Log Type. We will do this now.

# Creating a Custom Log Type

Open FirstGame.h . Here, we will define a new Log Type. This way, it will be defined in our other classes, such as MainCharacter . In FirstGame.h , just under #include "CoreMinimal.h" , add:

```
//Countess Log Type
DECLARE_LOG_CATEGORY_EXTERN(CountessLog, Log, All);
```

Now, in FirstGame.cpp , add:

```
//Countess Log
DEFINE_LOG_CATEGORY(CountessLog);
```

We have defined our own custom Log Type, called CountessLog . In FirstGame.h , we used DECLARE_LOG_CATEGORY_EXTERN to declare it. This macro takes three arguments. The first is the name of the custom Log Type. The second is the Default Verbosity. This argument will determine what level of Verbosity will be printed to the