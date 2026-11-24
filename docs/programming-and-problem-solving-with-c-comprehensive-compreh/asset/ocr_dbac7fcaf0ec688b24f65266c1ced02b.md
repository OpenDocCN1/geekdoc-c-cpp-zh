the level of main.

We'll soon take a closer look at the semantics of member function execution. For now, just note that we use different terminology (instance to which it is applied) as a way to remind ourselves that a function is executing in a different environment.

The first step in **Increment** is to declare a duplicate of the **TimeOfDay** object to which the function is applied. To do so, we need to call the parameterized constructor, passing the data members of the current object.

```
TimeOfDay TimeOfDay::Increment() const
{
    // Create a duplicate of Instance
    TimeOfDay result(hours, minutes, seconds); // Constructor call
}
```

Notice that we do not pass anything into the **Increment** function. Because it resides inside the current object (instance), it has access to all of the values it needs to create the new object.

Next the **seconds** data member (of the duplicate) is incremented. If this action makes the value greater than 59, **seconds** must be set to 0, and the **minutes** data member must be incremented. If it makes the value of **minutes** greater than 59, then it must be set to 0, and the **hours** data member must be incremented. If the **hours** data member becomes greater than 23, it must be set to 0.

```
result.seconds++;    // Increment seconds
if (result.seconds > 59)    // Adjust if seconds carry
{
    result.seconds = 0;
    result.minutes++;    // Adjust if minutes carry
    if (result.minutes > 59)
    {
        result.minutes = 0;
        result.hours++;    // Adjust if hours carry
        if (result.hours > 23)
            result.hours = 0;
    }
}
return result;
}
```

Look closely at the difference between how we accessed the member fields of the instance in the constructor call and how we access the fields of the result object. We can refer directly to members of the instance (**hours**, **minutes**, **seconds**). When we want to access members of another object, however, we must use dot notation, just as we did for a struct (result.**hours**, result.**minutes**, result.**seconds**).