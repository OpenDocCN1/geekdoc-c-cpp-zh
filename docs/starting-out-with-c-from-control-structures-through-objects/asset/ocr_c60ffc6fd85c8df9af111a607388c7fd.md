# Declaring the Type and Defining the Variables in One Statement

The following code uses two lines to declare an enumerated data type and define a variable of the type.

```
enum Car { PORSCHE, FERRARI, JAGUAR };
Car sportsCar;
```

C++ allows you to declare an enumerated data type and define one or more variables of the type in the same statement. The previous code could be combined into the following statement:

```
enum Car { PORSCHE, FERRARI, JAGUAR } sportsCar;
```

The following statement declares the Car data type and defines two variables: myCar and yourCar.

```
enum Car { PORSCHE, FERRARI, JAGUAR } myCar, yourCar;
```

For an additional example of this chapter's topics, see the High Adventure Travel Part 2 Case Study on this book's companion Web site at www.pearsonhighered.com/gaddis.

# Checkpoint

![](bbox=[0.15, 0.44, 0.6, 0.49])

+   11.21 Look at the following declaration.
+   enum Flower { ROSE, DAISY, PETUNIA };
+   In memory, what value will be stored for the enumerator ROSE? For DAISY? For PETUNIA?

+   11.22 What will the following code display?
+   enum { HOBBIT, ELF = 7, DRAGON };
+   cout << "HOBBIT << " " << ELF << " " << DRAGON << endl;

+   11.23 Does the enumerated data type declared in Checkpoint Question 11.22 have a name, or is it anonymous?

+   11.24 What will the following code display?
+   enum Letters { Z, Y, X };
+   if ( Z > X )
+      cout << "Z is greater than X.\\n";
+   else
+      cout << "Z is not greater than X.\\n";

+   11.25 Will the following code cause an error, or will it compile without any errors? If it causes an error, rewrite it so it compiles.
+   enum Color { RED, GREEN, BLUE };
+   Color c;
+   c = 0;

+   11.26 Will the following code cause an error, or will it compile without any errors? If it causes an error, rewrite it so it compiles.
+   enum Color { RED, GREEN, BLUE };
+   Color c = RED;
+   c++;