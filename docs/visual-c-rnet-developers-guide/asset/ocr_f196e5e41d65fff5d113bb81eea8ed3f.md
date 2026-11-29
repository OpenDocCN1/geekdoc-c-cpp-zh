![](bbox=[0.19, 0.08, 0.62, 0.33])

# Figure 12-1: Using ILDASM can reveal low-level details about your code.

Each assembly element has a specific purpose and a symbol associated with it. For example, the red right arrow represents a module heading. ILDASM uses it for information directive, class declarations, and manifest information. Likewise, ILDASM uses a shield for namespaces, purple squares for methods, diamonds for fields, up arrows for properties, and down arrows for events.

If you double-click any of the entries shown in Figure 12-1, you'll see a disassembly of that element. The disassembly is useful only for managed code—you'll find it nearly useless for anything else, even in a mixed environment. Figure 12-2 shows an example of the disassembly for the Test_Click() event handler.

![](bbox=[0.19, 0.53, 0.62, 0.68])

# Figure 12-2: Use code disassembly to see how the compiler turns your code into IL.

As you can see, the output really does look similar to assembly language. CLR uses a stack-based approach to working with data—there aren't any registers. If an application wants to add two numbers, it must first load the two numbers on the stack, then call the add routine. The add routine will pop the two numbers from the stack, add them, and then push the result back onto the stack. Of course, CLR also relies on memory to store objects—only values appear on the stack.

If you look at the source code for the Test_Click() event handler again, you'll notice it contains a single call to MessageBox::Show(). The call requires four arguments in this case. Look at the series of instructions shown in Figure 12-2. The LD* instructions load the stack with the data required for the call to MessageBox::Show(). However, there's more going on in the disassembly than a single call. Notice the LDSFLDA (load static field) instruction. The next instruction is a call to NEWOBJ. The NEWOBJ call "boxes" the static