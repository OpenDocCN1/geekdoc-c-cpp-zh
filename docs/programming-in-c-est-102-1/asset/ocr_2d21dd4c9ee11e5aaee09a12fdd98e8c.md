And, the compiler starts executing the codes inside functionName()). The control of the program jumps back to the main() function once code inside the function definition is executed.

# How function works in C programming?

![](bbox=[0.2, 0.14, 0.78, 0.47])

# 4.1.4 Declaration / Defining a function

```
return_type function_name (argument list)
{
    Set of statements – Block of code
}
```

return_type: Return type can be of any data type such as int, double, char, void, short etc. Don’t worry! You will understand these terms better once you go through the examples below.

function_name: It can be anything, however it is advised to have a meaningful name for the functions so that it would be easy to understand the purpose of function just by seeing its name. Like primechecker , addnumbers etc

argument list: Argument list contains variables names along with their data types. These arguments are kind of inputs for the function. For example – A function which is used to add two integer variables, will be having two integer argument say (int a,int b).

Block of code: Set of C statements, which will be executed whenever a call will be made to the function.