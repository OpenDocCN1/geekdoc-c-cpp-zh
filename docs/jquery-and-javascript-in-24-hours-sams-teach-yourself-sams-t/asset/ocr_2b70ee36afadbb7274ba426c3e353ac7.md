+   > For really long blocks, you should put a comment after the close brace identifying the purpose of the block. When you look at the close brace and are not sure where the open brace is, that is a “really long block.” For example:
+   
+   if (condition == true)
+   {
+       // many lines of code including other blocks
+   
+       // more lines of code including other blocks
+   
+       // even more lines of code including other blocks
+   } // if (condition == true)

+   > No code should appear on the same line as a brace. For example:
+   
+   if (condition == true)
+   {
+       j = k;
+       someFunction();
+   }
+   else;

# Long Lines

Keep lines to the width that can be displayed on a single screen. Code that is off to the right is easily overlooked, and scrolling horizontally is annoying. When a line is broken, indent the following lines. Try to break the line at a reasonable place, and try to leave the intervening operator at the end of the previous line (as opposed to the beginning of the following line) so that it is clear that the line does not stand alone and that there is more coming.

Try to keep your functions short enough to show the entire function on one page.

Tab size should be three or four spaces. Make sure your editor converts each tab to that size.

# switch Statements

Indent switch statements as follows to conserve horizontal space:

```
switch(variable)
{
    case ValueOne:
        actionOne();
        break;
    case ValueTwo:
        actionTwo();
        break;
}
```