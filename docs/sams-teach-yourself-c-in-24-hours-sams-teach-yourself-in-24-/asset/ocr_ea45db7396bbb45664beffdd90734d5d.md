The special character \t in Listing 10.1 causes a tab character to be inserted in the output. This is a simple way of creating columns. There are other useful characters like this in addition to the newline character \n. The \\ character is used to display a backslash. The \" character is used to display a double quote. The \' character is used to display a single quote.

Three variables are declared and initialized: a short in line 5, an unsigned long in line 6, and a long in line 7. Their values and addresses are displayed in lines 9–14 by using the address of operator &.

The value of shortVar is 5 (as expected), and its address is 0x8f9c:ffff. This complicated address is computer specific and can change slightly each time the program is run. Your results will differ. What doesn't change, however, is that the difference in the first two addresses is 4 bytes if your computer uses 4-byte short integers. The difference between the second and third is 8 bytes if your computer uses 4-byte long integers. Figure 10.2 illustrates how the variables in this program would be stored in memory. (Note that on some computers the difference will be 4 bytes on both, depending on how your compiler is configured.)

![](bbox=[0.07, 0.53, 0.9, 0.76])

# FIGURE 10.2 Illustration of variable storage.

There is no reason why you would need to know the actual numeric value of the address of each variable. What you care about is that each one has an address and that the right amount of memory is set aside.