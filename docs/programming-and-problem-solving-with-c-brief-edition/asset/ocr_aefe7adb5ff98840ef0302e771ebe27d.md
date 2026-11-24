Notice that we do not pass anything into the **Increment** function. Because it resides inside the current object (instance), it has access to all of the values it needs to create the new object.

Next the **seconds** data member (of the duplicate) is incremented. If this action makes the value greater than 59, **seconds** must be set to 0, and the **minutes** data member must be incremented. If it makes the value of **minutes** greater than 59, then it must be set to 0, and the **hours** data member must be incremented. If the **hours** data member becomes greater than 23, it must be set to 0.

```
result.seconds++;    // Increment seconds
if (result.seconds > 59)    // Adjust if seconds carry
{
    result.seconds = 0;
    result.minutes++;
    if (result.minutes > 59)    // Adjust if minutes carry
    {
        result.minutes = 0;
        result.hours++;
        if (result.hours > 23)    // Adjust if hours carry
            result.hours = 0;
    }
}
return result;
}
```

Look closely at the difference between how we accessed the member fields of the instance in the constructor call and how we access the fields of the **result** object. We can refer directly to members of the instance (**hours**, **minutes**, **seconds**). When we want to access members of another object, however, we must use dot notation, just as we did for a struct (**result.hours**, **result.minutes**, **result.seconds**).

Wait—how can we access the data members of the **result** object? Aren't they private? Yes, but in C++, the **private** keyword only restricts access by client code. Within the implementation of a class, we are allowed to access the private members of any objects of the same class.

# Write

To make the time uniform, we want to print two digits for each field, so we must check whether the value in each field is a single digit. If it is, we must print a 0 before we print the value. Again, notice that nothing is passed into **Write**—it automatically has access to the member fields of the instance.

```
void TimeOfDay::Write() const
{
    if (hours < 10)
        cout << '0';
    cout << hours << ':';
    if (minutes < 10)
        cout << '0';
    cout << minutes << ':';
    if (seconds < 10)
        cout << '0';
    cout << seconds;
}
```