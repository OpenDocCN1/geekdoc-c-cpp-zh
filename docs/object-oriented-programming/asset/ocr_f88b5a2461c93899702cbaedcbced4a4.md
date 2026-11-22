```
int i=1;
//setting the value to 1
for(i=1;i<=20;i=i+2)
{
    System.out.println(i);
}
}
}
```

In Listing 20, the first ten odd numbers are displayed with the help of for loop. Firstly, variable i is set to 1. To display odd numbers, i gets incremented by 2 in each iteration. The evaluation becomes false once the value of i exceeds 20 and the loop terminates, as shown in Figure 20:

![](bbox=[0.33, 0.32, 0.73, 0.49])

Figure 20: Showing the Output of the ForDemo Program

In Figure 20, the odd numbers up to 20 are displayed with the help of for loop. The next type of iteration statement that you are going to learn is for-each loop. This loop executes statements for each element of the collection.

# Using for-each Loop

The for-each loop is specifically designed to handle the elements of a collection. A collection is represented by a group of objects. Array is an example of collection since it stores a group of objects, such as integer values or strings. Similarly, the classes of java.util package are also developed to handle a group of objects. The for-each loop repeatedly executes a group of statements for each element of the collection. Following is the general syntax for using the for-each loop:

```
for(var :collection)
{
    Statements:
}
```

In the preceding syntax, var represents each element of the collection one by one. For instance, there is a collection of 5 elements then this loop will execute 5 times and the var will represent these elements one by one. Let s understand the use of for-each loop with the help of the ForEachDemo.java file shown in Listing 21 (you can find the ForEachDemo.java file on the CD in the code/chapter 4 folder):