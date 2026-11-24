the ride if they meet both requirements. If not, an appropriate error message is printed out:

```
if (height >= 48) {
    if (ticket == 1)
        printf("Enjoy the ride!\n");
    else
        printf("Please buy a ticket.\n");
}
else {
    printf("Sorry, you are not tall enough. ");
    printf("Please wait until next year!\n");
}
```

If the height is less than 48, then it should be fairly clear that everything in between the first set of curly braces gets skipped and the following output appears:

Sorry, you are not tall enough. Please wait until next year.

(This output happens regardless of whether a ticket was purchased for the short customer.)

If height is 48 or greater, then we enter the body of the if-clause. Here, we evaluate the value of the variable ticket. If ticket is 1, meaning that we have purchased a ticket, the output is:

Enjoy the ride!

Otherwise, if we were tall enough but we had no ticket, the following output would appear:

Please buy a ticket.

# Flow Chart

Following is a flow chart that corresponds to this code segment:

![](bbox=[0.21, 0.73, 0.6, 0.93])