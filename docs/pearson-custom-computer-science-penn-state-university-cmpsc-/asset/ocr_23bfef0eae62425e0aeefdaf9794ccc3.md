a program collects from the outside world. It can be sent to the program from the disk, who is entering data at the keyboard or using the mouse. It can also be read from disk files or hardware devices connected to the computer. Program 1 allows the user to enter two pieces of information: the number of hours worked and the hourly pay rate. Lines 11 and 15 use the cin (pronounced “see in”) object to perform these input operations:

```
cin >> hours;
cin >> rate;
```

Once information is gathered from the outside world, a program usually processes it in some manner. In Program 1, the hours worked and hourly pay rate are multiplied in line 18 and the result is assigned to the pay variable:

```
pay = hours * rate;
```

Output is information that a program sends to the outside world. It can be words or graphics displayed on a screen, a report sent to the printer, data stored in a file, or information sent to any device connected to the computer. Lines 10, 14, and 21 in Program 1 all perform output:

```
cout << "How many hours did you work? ";
cout << "How much do you get paid per hour? ";
cout << "You have earned $" << pay << endl;
```

These lines use the cout (pronounced “see out”) object to display messages on the computer’s screen.

# Checkpoint

+   18 Describe the difference between a key word and a programmer-defined identifier.
+   19 Describe the difference between operators and punctuation symbols.
+   20 Describe the difference between a program line and a statement.
+   21 Why are variables called “variable”?
+   22 What happens to a variable’s current contents when a new value is stored there?
+   23 What must take place in a program before a variable is used?
+   24 What are the three primary activities of a program?

# The Programming Process

CONCEPT: The programming process consists of several steps, which include design, creation, testing, and debugging activities.

# Designing and Creating a Program

Now that you have been introduced to what a program is, it’s time to consider the process of creating a program. Quite often, when inexperienced students are given programming assignments, they have trouble getting started because they don’t know what to do first. If you find yourself in this dilemma, the steps listed in Figure 11 may help. These are the steps recommended for the process of writing a program.