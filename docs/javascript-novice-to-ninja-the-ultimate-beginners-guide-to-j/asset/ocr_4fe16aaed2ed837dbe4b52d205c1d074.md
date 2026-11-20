useful when trying to track down bugs. Here are the links to the debugger documentation for each of the major browsers:

+   - Firefox
+   - Edge
+   - Chrome
+   - Safari

One of the most useful commands is the debugger keyword. This will create a breakpoint in your code that will pause the execution of the code and allow you to see where the program is currently up to. You can also hover over any variables to see what value they hold at that point. The program can then be restarted by clicking on the play button.

The example below shows how the debugger command can be used in the amIOldEnough() function. If you try entering the code below into your browser's console, then invoke the amIOldEnough() function, the browser's debugging tool will automatically kick in and you'll be able see the value of the age variable by hovering over it:

```
function amIOldEnough(age){
debugger;
if (age < 12) {
debugger;
return 'No, sorry.';
} else if (age < 18) {
debugger;
return 'Only if you are accompanied by an adult.';
} else {
debugger;
return 'Yep, come on in!';
```