However, suppose that if the age is that of an adult, we would like to identify also whether this is the age of someone who is 65 or older, an age commonly described as a “senior.” This is comparable to asking the follow-up question,

> “Is the person also aged 65 or older?”

To modify our program to ask this follow-up question, we need to add an if statement inside our existing if clause:

```
int age;
age = int( random(1, 100) );
println("Age: " + age);

if (age >= 18)
{
    println("Adult");

    if (age >= 65)
    {
        println("Senior");
    }
}
else
{
    println("Minor");
}
```

This is an example of a nested if statement. The outside if statement is sometimes known as the outer if statement. The inside if statement is sometimes known as the inner if statement.

![](bbox=[0.205, 0.65, 0.795, 0.83])

Now, when we run this program, the age of a minor is identified:

Age: 6
Minor