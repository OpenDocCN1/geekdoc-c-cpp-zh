This is because R is a functional programming language. Most things that you do within the language are invoked by calling a function. To demonstrate, as well as to show some of the functionality provided by R Tools for Visual Studio, we'll create the prototypical Hello World application.

To get started, double-click on the script.R file in the Solution Explorer. This opens up an editor for your R script. Type in the following lines of code:

```
say_hello <- function(name, extra) {
    print(paste("Hello ", name, "!", sep = ""))
}
```

This code creates a function and assigns it to say_hello. There are a number of items to take note of in this short snippet. First, the <- is the assignment operator. If you are used to working with C# or Visual Basic, this would typically be the equal sign. And the R editor window is nice enough to recognize that your fingers might actually type = without thinking. It will automatically convert your = into <- on your behalf.

The rest of the snippet is relatively straightforward. The print function is used to send output to the current window. The paste function is used to concatenate strings. You can see that not only are positional parameters allowed, but also named parameters. The sep parameter allows you to define the character that appears between each of the parameters passed into paste.

Now that the code has been written, it needs to be executed. This involves moving the code to the R Interactive window. Although you could cut and paste the code, the editor window offers a faster way. Select all three lines in the window and use Ctrl+Enter. This copies the code to the interactive window and executes it.

Now that the code has been executed, there is a say_hello function available to you. It is available through IntelliSense in the script editor (see Figure 29-5) or in the Interactive window.