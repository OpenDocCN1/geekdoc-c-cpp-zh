# Function Calls and Stack

A stack is used by programming languages for implementing function calls. Let us see how this is done with the help of a sample program.

```
/* Program 90 */
main()
{
    display();
    show();
    puts ("a");
}
```

```
display()
{
    puts ("inside show");
}
```

Let us see how this program gets executed. On being run it is loaded in its entirety into memory. Let us assume that the two functions display() and show() are stored from memory location 1000 and 2000 respectively. While executing any program the computer stores the address of the next instruction to get executed in registers CS (code segment) and IP (instruction pointer). The CS register holds the segment address, whereas IP holds the offset address. Thus when the execution of main() begins and the call to the function display() is encountered, CS:IP would hold the address 510 (refer Figure 7.6). Being a called function the control should now reach display(). However, if it were to go directly to display() to execute the function it would not know where to return after executing the function. That's where the stack comes in. The computer first pushes the address of the next executable instruction (in our case 510) on the stack and then only transfers the control to the function display(). While executing statement in display() CS:IP would contain the address of the next executable

instruction within the function. Once all instructions in the function display() have been executed the control returns back to main(). But where in main()? At the next instruction from where display() was called. That is at location number 510. But how would the computer know that the control should come back to 510 and not 515? Remember we earlier stored 510 on the stack? This value is now popped from the stack into CS:IP. Thus the control comes back to address 510 after executing the function display(). Exactly similar procedure takes place when the function show() is called. The entire process is shown in Figure 7.6.