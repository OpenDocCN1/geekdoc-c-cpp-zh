```
printf ("About time soccer players learnt C\n" );
printf ("and said goodbye! adieu! to soccer\n" ) ;
exit ( ) ; /* terminates program execution */
sos :
printf ("To err is human!\n" );
return 0 ;
```

And here are two sample runs of the program...

Enter the number of goals scored against India 3
To err is human!
Enter the number of goals scored against India ?
About time soccer players learnt C
and said goodbye! adieu! to soccer

A few remarks about the program would make the things clearer.

+   - If the condition is satisfied, goto statement transfers control to the label sos, causing printf() following sos to be executed.

+   - The label can be on a separate line or on the same line as the statement following it, as in,
+   sos : printf ("To err is human!\n") ;

+   - Any number of gotos can take the control to the same label.

+   - exit() is a standard library function that terminates the execution of the program. It is necessary to use this function since we don't want the statement
+   printf ("To err is human!\n" ) ;
+   to get executed after execution of the else block.
+   For exit() to work, we need to #include the file 'stdlib.h'.

+   - The only programming situation in favor of using goto is when we want to take the control out of the loop that is contained in several other loops. The following program illustrates this: