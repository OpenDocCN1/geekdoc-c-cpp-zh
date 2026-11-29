dialog when someone opens it for its ISA, so you’ll want to add some additional text to the version information for your DLL as well.

+   4. Type **Display a string from the client.** in the Extension Description field.
+   5. Click Finish. The ISAPI Extension Wizard will create the required program shell for you.

# Adding Some Code

At this point, we need to do three things to the skeleton that the ISAPI Extension Wizard has created for us to make the extension functional. The first task is to create a parse map for the new function we want to add. You’ll find the parse map near the beginning of the DispStr.CPP file. Listing 11-1 shows the code you’ll need to add to the parse map so that we’ll be able to access the new function from the HTML page.

# Listing 11-1

```
//
// command-parsing map

BEGIN_PARSE_MAP(CDispStrExtension, CHttpServer)
    // Our special DisplayStr parse command.
    ON_PARSE_COMMAND(DisplayStr, CDispStrExtension, ITS_PSTR)
    ON_PARSE_COMMAND_PARAMS("string='No String Supplied'")

    // Default parse command
    ON_PARSE_COMMAND(Default, CDispStrExtension, ITS_EMPTY)
    DEFAULT_PARSE_COMMAND(Default, CDispStrExtension)
END_PARSE_MAP(CDispStrExtension)
```

Even though you had to add only two lines of code to make this example work, we’re actually concerned with three lines of code. The ON_PARSE_COMMAND() macro allows you to define a new function. Notice that we supply a function name, the class in which the function is supplied, and the type of parameters the function will use. The ON_PARSE_COMMAND() macro requires a parameter entry, even if you don’t need any parameters to make the function work. Notice that the Default function uses a value of ITS_EMPTY since it doesn’t need any parameters, but that our new function, DisplayStr, has a parameter of ITS_PSTR because it requires a string pointer.

That brings us to the ON_PARSE_COMMAND_PARAMS() macro on the next line. You have to tell Visual C++ how to deal with the parameters for your function. For example, if we had wanted to force the user to supply a string value for our function, we’d simply have “string” in the ON_PARSE_COMMAND_PARAMS() macro. Since we don’t absolutely have to have the user supply a string to use our function, I’ve supplied a default value of “No String Supplied.” Be aware that the query will fail if you require a parameter and the user doesn’t supply it. Finally, you need to tell Visual C++ which function to use as a default using the DEFAULT_PARSE_COMMAND() macro. Since the Default function is just fine, in this case, I didn’t change the default setting.