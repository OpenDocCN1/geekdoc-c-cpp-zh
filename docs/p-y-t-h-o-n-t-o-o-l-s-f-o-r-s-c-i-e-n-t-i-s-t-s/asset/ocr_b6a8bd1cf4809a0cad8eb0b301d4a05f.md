```
In [38]: ● while password != "Python":
    ...:     password = input("Enter your password: ")
    ...:     count += 1
    ...: ● if count > 3:
    ...:         print("No more tries.")
    ...:         break
```

In this example, we first create an empty password variable and set a count variable to 0. We then start a loop using the while keyword ● If password does not equal "Python," the indented while clause will prompt the user to enter a password. It then increments the count variable by 1 and uses an if statement to check if the number of allowed counts has been exceeded ●. If this evaluates to True, the user is informed that they have exceeded the allowed number of attempts, and the break keyword ends the loop. If count is less than or equal to 3, the loop will continue prompting the user for a password. If the user enters the correct password, the loop ends without fanfare.

Figure 10-4 documents this loop in a flowchart. Note how both the while and if conditions are marked by diamonds. This is because they represent decision points.

![](bbox=[0.23, 0.42, 0.85, 0.85])

Figure 10-4: The flowchart for the password while loop