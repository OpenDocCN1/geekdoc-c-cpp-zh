The code in Figure 4-6 gives the user a second chance to enter valid input when the first input is not correct. However, what happens if the user enters an invalid response the second time? Using the code in Figure 4-6, the second invalid response would be assumed to be a “False” response. Of course, you could test the user’s second response with an if statement, and if the response was still not “T” or “F,” you could prompt the user a third time, but no matter how many “chances to get it right” you include in the program, the user might still enter an invalid response at each opportunity.

To prevent the program from continuing without a valid user response, the superior method is to use a loop like the one shown in Figure 4-7. The if statement in the earlier examples has been replaced by a (shaded) while statement. In this code segment the user enters a response, and while the response continues to be an invalid one, the user is repeatedly presented with the question and another chance to respond. The program in Figure 4-7 will never progress past the while loop until a valid entry is made.

```
cin >> userResponse;
while(userResponse != 'T' && userResponse != 'F')
{
  cout << "Invalid response. Please enter a T or an F" <<
  endl;
  cin >> userResponse;
}
if(userResponse == 'T')
  cout << "You responded True" << endl;
else
  cout << "You responded False" << endl;

// Callout: Now, the response must be 'T' or 'F', so if it is not 'T' it is valid to assume it is 'F'.
```

Figure 4-7 Using a loop to ensure a valid user entry

If you examine the code segment in Figure 4-7, you will find that the data-entry loop contains the three pieces that all loops contain:

+   - The loop control variable is initialized. In this case, the loop control variable is userResponse, and it is initialized when the user makes the first entry.
+   - The loop control variable is compared to another value. In this case, userResponse is compared to “T” and “F”.
+   - Within the loop body, the loop control variable is altered. In this case, userResponse is altered by the user’s next response.

# A TYPICAL LOOP: READING INPUT RECORDS

Businesses very frequently use computer programs to process hundreds or even millions of records. For example, a credit card company might print several million customer bills each month. Each customer’s data is read into memory and processed, following the same