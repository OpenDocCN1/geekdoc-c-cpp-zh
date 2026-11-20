# STEP 6

Back to the basic_math.py window: at the top of the code enter:

```
from minimath import *
```

This will import the function definitions as a module. Press F5 to save and execute the program to see it in action.

![](bbox=[0.065, 0.22, 0.49, 0.365])

# STEP 7

You can now use the code further to make the program a little more advanced, fully utilising the newly created module. Include some user interaction by creating a basic menu the user can choose from.

```
print("Select operation.\n")
print("1.Times by two")
print("2.Times by Three")
print("3.Square")
print("4.Power of")
choice = input("\nEnter choice (1/2/3/4):")
```

![](bbox=[0.065, 0.54, 0.49, 0.635])

# STEP 8

Now we can add the user input to get the number the code will work on:

```
num1 = int(input("\nEnter number: "))
```

This will save the user-entered number as the variable num1.

![](bbox=[0.065, 0.73, 0.49, 0.94])

# STEP 9

Finally, you can now create a range of if statements to determine what to do with the number and utilise the newly created function definitions:

```
if choice == '1':
    print(timestwo(num1))
elif choice == '2':
    print(timesthree(num1))
elif choice == '3':
    print(square(num1))
elif choice == '4':
    num2 = int(input("Enter second number: "))
    print(power(num1, num2))
else:
    print("Invalid input")
```

![](bbox=[0.505, 0.35, 0.935, 0.7])

# STEP 10

Note that for the last available options, the Power of choice, we've added a second variable, num2. This passes a second number through the function definition called power. Save and execute the program to see it in action.

![](bbox=[0.505, 0.78, 0.935, 0.94])