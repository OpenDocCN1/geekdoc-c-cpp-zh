# STEP 5

If you want code to add up user inputted numbers until the user enters zero:

```
{
float number, sum = 0.0;
cout << "***** Program to execute a Do...
While loop continuously *****" << endl;
cout << "\nEnter 0 to stop and display the sum of all the numbers entered\n" << endl;
cout << "\n-------------------------------------------\n" << endl;
do {
cout<<"\nPlease enter a number: ";
cin>>number;
sum += number;
}
while(number != 0.0);
cout<<"Total sum of all numbers: "<<sum;
return 0;
}
```

![](bbox=[0.065, 0.42, 0.485, 0.65])

# STEP 8

Finally, the while statement checks the condition of the variable number. If the user has entered zero, then the loop is terminated, if not then it continues indefinitely. When the user finally enters zero, the value of sum, the total value of all the user's input, is displayed. The loop, and the program, then ends.

![](bbox=[0.505, 0.22, 0.935, 0.33])

# STEP 9

Using the countdown and Blast Off! code used previously, a do... while loop would look like:

```
{
int a = 10;
do
{
cout << a << endl;
a = a - 1;
}
while ( a != 0 );
cout << "\nBlast Off!" << endl;
return 0;
}
```

![](bbox=[0.505, 0.57, 0.935, 0.75])

# STEP 6

The code from Step 5 works as follows: two floating point variables are assigned, number and sum, both with the value of 0.0. There is a brief set of instructions for the user, then the do... while loop begins.

```
{
float number, sum = 0.0;
cout << "***** Program to execute a Do... While loop continuously *****" << endl;
cout << "\nEnter 0 to stop and display the sum of all the numbers entered\n" << endl;
cout << "\n-------------------------------------------\n" << endl;
```

# STEP 7

The do... while loop in this instance asks the user to input a number, which you assigned to the float variable, number. The calculation step uses the second floating point variable, sum, which adds the value of number every time the user enters a new value.

```
do {
cout << "\nPlease enter a number: ";
cin >> number;
sum += number;
```

# STEP 10

The main advantage of using a do... while loop is because it's an exit-condition loop; whereas a while loop is an entry-control loop. Therefore, if your code requires a loop that needs to be executed at least once (for example, to check the number of lives in a game), then a do... while loop is perfect.

![](bbox=[0.505, 0.85, 0.935, 0.94])