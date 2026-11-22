# Listing 15: Using multiple if-else Statements

```
class MultiIfElseDemo
{
    public static void main(String[] args)
    {
        int i=1;
        if(i==1)
        {
            System.out.println("It's Monday today");
        }
        else if(i==2)
        {
            System.out.println("It's Tuesday today");
        }
        else if(i==3)
        {
            System.out.println("It's Wednesday today");
        }
        else if(i==4)
        {
            System.out.println("It's Trursday today");
        }
        else if(i==5)
        {
            System.out.println("It's Friday today");
        }
        else
        {
            System.out.println("Not a working day!!!");
        }
    }
}
```

In Listing 15, the MultiIfElseDemo class is created with multiple if-else statements. The conditions of all the if statements are evaluated until one results to be true. If none of the if statement returns true result, the else block is executed. In the MultiIfElseDemo class, the first if statement evaluates to true and shows result as shown in Figure 15:

![](bbox=[0.33, 0.67, 0.73, 0.77])

# Figure 15: Showing the Output of the MultiIfElseDemo Class

In Figure 15, the statement inside the first if block is displayed as output. Another alternative of using multiple if-else statements is switch statement in Java. Let's discuss about the switch statement in the following section.