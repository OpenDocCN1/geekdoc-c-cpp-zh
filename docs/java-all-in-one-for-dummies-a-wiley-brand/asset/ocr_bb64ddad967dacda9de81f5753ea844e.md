# Chapter 6: Using BigDecimals

# In This Chapter

+   - Understanding the problem with double arithmetic in Java
+   - Solving the double problem with the BigDecimal class
+   - Creating objects with BigDecimal
+   - Doing arithmetic with BigDecimal objects
+   - Discovering other things to do with BigDecimal

You would think that arithmetic would be one area in which any programming language would excel. After all, computers were conceived as enormous calculating machines.

Alas, Java doesn't always do arithmetic the way you'd like. In this chapter, you discover why. Then you work around Java's inherent arithmetic limitations by using a special class designed for just that purpose: the BigDecimal class. BigDecimal is a pain to use, but just about any program that does financial calculations should use it.

# Seeing Why Java Can't Add

Every schoolboy (and schoolgirl) knows that ten pennies make a dime. You can write a Java program to prove this simple assertion. I created a double variable named dime and assigned it the value 0.10. Next, I created another double variable named penny and assigned it the value 0.01. Then I made a for loop that added the penny ten times to a third double variable named tenPennies. Finally, I used an if statement to see whether ten pennies really do equal a dime. The code for this program is shown in Listing 6-1.

# Listing 6-1: The New Math

```
public class TenPennies
{
    public static void main (String[] args)
    {
        System.out.printIn("Welcome to the New Math..." +
            "Or, Why Java Can't Add");
        double penny = 0.01; // this is a penny
        double dime = 0.10; // this is a dime
        (continued)
```