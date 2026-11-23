possible to debug your R application through Visual Studio. To start, go to the script.R editor window and select the `paste` function. Push the F9 function button to insert a breakpoint at this location. This sets a breakpoint on this line, but you can set the breakpoint using any of the other techniques available through Visual Studio. As well, you can set Conditions or Actions on the breakpoint.

Once you have the breakpoint configured as you wish, it’s a two-step process to launch the script in debug mode. First, you need to attach a debugger. Click on the Attach debugger button that is at the top of the Interactive window (visible in Figure 29-6). This initializes the debugging process for your scripts.

Next, you need to mark the script for debugging. Right-click in the editor window and select Source R Script from the context menu. This causes a `debug_source` command to be executed in the interactive window. You will see something resembling the following code (it will have your own path to the `script.R` file) appear in the interactive window.

```
rtvs:::debug_source("C:/Users/bruce/Source/Repos/Professional Visual Studio 2017/Chapter 29/R Sample Project/script.R", encoding = "Windows-1252")
```

This command marks each of the functions found in the script for debugging. After sourcing the script, you can execute the `say_hello` command. The function will be executed as before, but the breakpoint will be hit, as you can see in Figure 29-7.