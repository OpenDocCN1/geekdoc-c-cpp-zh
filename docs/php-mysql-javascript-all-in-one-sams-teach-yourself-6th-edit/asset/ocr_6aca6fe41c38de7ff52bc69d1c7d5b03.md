![](bbox=[0.085, 0.125, 0.815, 0.5])

**FIGURE 14.3** Accessing stored session variables.

Behind the scenes, PHP writes information to a temporary file on the web server. You can find out where this file is being written on your system by using the `session_save_path()` function. This function optionally accepts a path to a directory and then writes all session files to it. If you pass it no arguments, it returns a string representing the current directory to which it saves session files. On my system, the following prints `/tmp`:

```
echo session_save_path();
```

A glance at my /tmp directory reveals a number of files with names like the following:

```
sess_59e4adc6d76c9968ce293726d6db070
sess_a76c4eac1231b14afac269935c11dd95
sess_b50771a769c605ab77424d59c784ea0
```

Opening the file that matches the session ID I was allocated when I first ran Listing 14.5, I can see how the registered variables have been stored:

```
product|s:17:"Sonic Screwdriver";product2|s:8:"HAL 2000";
```

When a value is placed in the `$_SESSION` superglobal, PHP writes the variable name and value to a file. This information can be read and the variables resurrected later—as you have already