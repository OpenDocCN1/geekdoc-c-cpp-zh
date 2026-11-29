
![](img/a1b5599f48baeb859393ce93e4e978a5_397_0.png)

Figure 10.2: Using the LogTemp Logging Type

The first part of this message reads “LogTemp,” indicating the Log Type. Notice that this log is surrounded by other logs as well, with their own Log Types: LogBlueprintUserMessages, LogSlate, LogWorld, etc.

*LogTemp* is a temporary logging category. It’s used when developing and typically removed when the developer is done using it.

## Verbosity

The second argument for the UE_LOG macro is the verbosity. The verbosity of a given log determines whether that log will show up in the Output Log or the Log File. Verbosity levels include the following:

- Display: Logs with Display verbosity are printed to console and log files (activate the console with the tilde (~) key).
- Log: Logs with Log verbosity are printed to log files but not the console. You will still see these in the Output Log.
- Warning: Logs with Warning verbosity are printed to the console and to log files. By default, they appear yellow in the Output Log.
- Error: Logs with Error verbosity are printed to the console and to log files. By default, they appear red in the Output Log.
- Fatal: Logs with Error verbosity are printed to the console and to log files. These logs actually crash the game!

- Verbose: Logs with Verbose verbosity are printed to log files, but not the console. You will still see these in the Output Log.
- VeryVerbose: Logs with VeryVerbose verbosity are printed to log files, but not the console. You will still see these in the Output Log. These are used for logging more detailed information and typically they spam the output.

Thus far, we have only used the Warning verbosity level with the LogTemp Log Type. With yellow output text, the log messages are easy to spot among the gray text of the majority of the logging done in the Output Log. We can, however, choose any of the above verbosity levels for our Logs. The LogTemp Log Type will not print while using the Verbose or VeryVerbose Verbosity Levels, because these are higher Verbosity Levels than what the LogTemp type is set to. Keep in mind that using Fatal will cause a crash!

We can experiment with the Verbosity Levels by creating our own custom Log Type. We will do this now.

## Creating a Custom Log Type

Open FirstGame.h. Here, we will define a new Log Type. This way, it will be defined in our other classes, such as MainCharacter. In FirstGame.h, just under #include "CoreMinimal.h", add:

```
//Countess Log Type
DECLARE_LOG_CATEGORY_EXTERN(CountessLog, Log, All);
```

Now, in FirstGame.cpp, add:

```
//Countess Log
DEFINE_LOG_CATEGORY(CountessLog);
```

We have defined our own custom Log Type, called CountessLog. In FirstGame.h, we used DECLARE_LOG_CATEGORY_EXTERN to declare it. This macro takes three arguments. The first is the name of the custom Log Type. The second is the Default Verbosity. This argument will determine what level of Verbosity will be printed to the log in game. The third argument is Compile Time Verbosity. Logs that do not fit within this Verbosity will not even compile into the code!

Let’s see how these settings work. In MainCharacter.cpp, in BeginPlay, add the following:

```
UE_LOG(CountessLog, VeryVerbose, TEXT("CountessLog VeryVerbose"));
UE_LOG(CountessLog, Verbose, TEXT("CountessLog Verbose"));
UE_LOG(CountessLog, Warning, TEXT("CountessLog Warning"));
UE_LOG(CountessLog, Display, TEXT("CountessLog Display"));
UE_LOG(CountessLog, Log, TEXT("CountessLog Log"));
UE_LOG(CountessLog, Error, TEXT("CountessLog Error"));
//UE_LOG(CountessLog, Fatal, TEXT("CountessLog Fatal - This will crash the game!"));
```

We have used UE_LOG, specifying CountessLog as the Log Type. We use each of the above listed verbosities (commenting out the Fatal one, since we don't want our game to crash). Compiling and pressing Play results in the following printed to the Output Log:

![](img/a1b5599f48baeb859393ce93e4e978a5_399_0.png)

Figure 10.3: Printing Warning, Display, Log, and Error Log Types

In our declaration for CountessLog in FirstGame.h, we set our Compile Time Verbosity to All, meaning Logs of all Verbosities will compile into the code. However, we set the Default Verbosity to Log, which is lower than Verbose. VeryVerbose, of course, is even higher than Verbose. So all logs of higher Verbosity than Log will not be printed. This is why we do not see the “Verbose” and “VeryVerbose” log messages in Figure 10.3.

Now, go back into FirstGame.h and change the CountessLog declaration to:

```
DECLARE_LOG_CATEGORY_EXTERN(CountessLog, Verbose, All);
```

Compile and run the game again. The Output Log will now contain:

![](img/a1b5599f48baeb859393ce93e4e978a5_400_0.png)

Figure 10.4: Adding Verbose to the Countess Log

If you don't see the above results, you might need to close the Unreal Engine editor and reopen it after a fresh compile. Notice that we get the Verbose Log, but not the VeryVerbose Log. This is of course because VeryVerbose is more verbose than Verbose. Now, change the CountessLog declaration to:

```
DECLARE_LOG_CATEGORY_EXTERN(CountessLog, VeryVerbose, All);
```

And now we get the following printed to the Output Log:

![](img/a1b5599f48baeb859393ce93e4e978a5_400_1.png)

Figure 10.5: Adding VeryVerbose to the Countess Log

This is because we have raised the Verbosity for CountessLog to VeryVerbose, allowing for Logs declared with the verbosity level of VeryVerbose to be printed.

Now we can see the results of changing the Compile Time Verbosity. Change the declaration of CountessLog to:

```
DECLARE_LOG_CATEGORY_EXTERN(CountessLog, VeryVerbose, Log);
```

And now we see that in the Output Log we get:

![](img/a1b5599f48baeb859393ce93e4e978a5_400_2.png)

Figure 10.6: Output Log with Log Level Compile Time Verbosity

This is because with the Compile Time Verbosity set to Log, Verbose and VeryVerbose logs don't even get compiled into the code. Setting the Compile Time Verbosity to Verbose will allow Verbose log messages, and setting it to VeryVerbose will allow VeryVerbose log messages.

We now understand the different Log Types and verbosities. We saw that warnings print yellow to the **Output Log** and errors print red. We saw how we could create our own custom Log Type and set its Default Verbosity and Compile Time Verbosity in order to control which logs of that type get printed based on their individual verbosities.

Logging to the **Output Log** and the game's Log File is useful. However, sometimes it's desired to print text to the game screen while playing. For this, we can print debug messages. We will dive into these now.

## Printing Debug Messages and Creating Debug Macros

The class UEngine contains a function for adding debug messages to the screen. Actors inherit the variable GEngine, which can be used to call this function. It is used as follows. Place the following in *MainCharacter.cpp, in BeginPlay*:

```
if (GEngine)
{
    GEngine->AddOnScreenDebugMessage(-1, 1.5f, FColor::Blue,
    TEXT("Printing a message to the screen"), false);
}
```

Depending on your version of Unreal Engine, you may need the following includes (Intellisense will happily remind you that the UEngine class is undefined if you need them):

```
#include "EngineGlobals.h"
#include "Engine/Engine.h"
```

The function AddOnScreenDebugMessage takes several arguments. The first is the Key. If the integer passed in is a positive number, only one message using that particular key will show on the screen at a time. This is useful for avoiding spamming the screen with messages. If -1 is passed in, the message will print to the screen regardless of whether or not messages using the -1 key are already displayed. Each new message pushes the previous message down by a line when it is printed. The second float parameter is the Time to Display and is in seconds. The third parameter is of type FColor, a struct representing a color. The FColor struct contains several variables corresponding to basic colors and you can see them all in Color.h. The next parameter of FString type is the Debug Message. You can simply pass in a TEXT macro as we did, or you can create an FString and pass it in. We will do this shortly. The final argument we passed in is a Boolean for whether the newer messages should show up on top, pushing older messages below it, or show up under older messages. This argument has the default value of true, so it can be omitted if false is not the desired value.

Pressing Play with the above code results in the following:

![](img/a1b5599f48baeb859393ce93e4e978a5_402_0.png)

Figure 10.7: Printing a Message to the Screen

Now we will see the results of using a key value other than -1. Add the following to MainCharacter.cpp, in Tick:

```
if (GEngine)
{
```
