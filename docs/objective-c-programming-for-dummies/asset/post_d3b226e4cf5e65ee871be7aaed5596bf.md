
void spendNoDollars (void) {
```

or

```
void spendNoDollars ( ) {
```

You could simply leave out the void in the argument list, and the compiler, when no arguments exist, assumes void. (This is as opposed to when you leave out the return type, in which case the compiler assumes an int.)

Just as you have been doing in the main function, you could have also declared variables inside the functions you code. These are called local variables:

```
float aLocalVariable = 1.2641;
```

When you declare a local variable and the function is called, memory is allocated for that variable and initialized if necessary.

For example, in Step 7 in the section “Thinking about an Application,” earlier in this chapter, you declared the following local variables in main:

```
float exchangeRate = 1.2500;
double budget = 1000.00;
double euroTransaction;
```

Execution begins at the open brace and continues through to the return statement. If the return type is void, the return statement is optional. If it isn’t present, execution returns to the calling function at the closing brace.

The format for calling a function includes specifying its name and enclosing its arguments in parentheses. Even if no arguments exist, you need the parentheses anyway. For that reason, the call to spendNoDollars is

![](img/c8314d682c4965b9dbd970a67d5e0ed1_149_0.png)

```
spendNoDollars();
```

This is how the compiler knows that this call is a call to a function and not the identifier of a variable or some other statement. The following call would generate admonishments from the compiler:

```
spendNoDollars;
```

All the various parts of a function are illustrated in Figure 5-3.

Getting back to spendDollars: You created a new function with one argument and no return type. Also notice the general format for the name is lowercase.

**Figure 5-3**
The parts of a function.

| Return Type | Function Name | Function arguments |
|---|---|---|
| void | doSomethingForMe | (int useThis, float useThisToo) { function body } |

In main, you call the function spendDollars with the variable numberDollars (which is a double) as the argument. This corresponds to the double dollars argument in the spendDollars function declaration.

At the point at which the function is called from within main, the control is lost by main and passed to the function spendDollars.

The argument is treated exactly the same way that other local variable declarations are treated. That is, when you call the function

```
void spendDollars (double dollars) {
    vacationBudget.budget -= dollars;
}
```

you are actually declaring a local variable double dollars that is initialized when the function is called with the value that you passed in as the argument. The only difference between double dollars and something like

```
float numberDollars = 100;
```

is that the variable dollars sits in the declaration, separated by commas, rather than in the body of the function.

You need to understand another thing. When you call the function

```
spendDollars (numberDollars);
```

the dollars function argument is a copy of numberDollars.

> **REMEMBER**
> If you modify dollars in the spendDollars function, it will not affect numberDollars in main. That is because when a function is called, the arguments are copies of the variables you use as the arguments.

Within the function spendDollars, you could also further assign these arguments to local variables if you wanted to; but in this function, you just use the argument to subtract the amount from the budget.

The closing brace, }, terminates the function spendDollars and returns the control back to the function that called it in the first place (in this case, main), and the program continues chugging along from the same point at which it made the function call.

You also can have a return statement in the function. For example, if you want to also return the value of the euro charge transaction to main, you can declare and implement the function in this way:

```
double returnDollarsSpent (double euros) {
    vacationBudget.euroTransaction =
    euros*vacationBudget.exchangeRate;
    vacationBudget.budget = vacationBudget.euroTransaction;
    return vacationBudget.euroTransaction;
}
```

And the statement

```
return vacationBudget.euroTransaction;
```

returns control to main. You can see the relationship between how a similar function is called and its various parts in Figure 5-4.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_151_0.png)

At this point, go back to main and look at it again:

```
int main (int argc, const char * argv[])
```

main is nothing more than a function with two arguments — int argc and const char * argv[] — that returns an int. (Note: The second argument is an array, which I explain in Chapter 7.)

## Scope of variables

Although I haven't gotten into classes and encapsulation yet (which I explain a little in Chapter 3), you do need to realize that variables are not accessible from every nook and cranny in your program. In the preceding examples, variables are accessible only within the function in which they are declared (that is, within the braces). This is also referred to as scoped to the function.

There is actually a little more to it than that. You can have braces (which define a block) within a function, in which case variables are scoped within that code block. A code block is a group of statements grouped together in a block enclosed in braces: { }, as shown here:

```
{
 statement1;
 statement2;
 statement3;
 }
```

(You see examples of blocks in Chapter 4, where I explain if statements, and you see a lot more of them in Chapter 9, where I explain more about loops and control structures.)

That means that earlier in the main function

```
int main (int argc, const char * argv[]) {
 budget vacationBudget;
 }
```

the variable budget was accessible only to instructions within the main function.

So if you move the code in main

```
vacationBudget.budget -= dollars
```

into the function spendDollars, you won't have access to vacationBudget.budget any longer.

You may want to try this yourself.

To be able to access vacationBudget from any function, you have to make it global, by moving both its definition (the struct statement) and subsequent declaration (budget vacationBudget;) to the file scope (that is, in the file but not within any particular function). That's what happened when you did the following:

```
#import <Foundation/Foundation.h>
typedef struct {
 float exchangeRate;
 double budget;
 double euroTransaction;
 } budget;
budget vacationBudget;
```

Well, in general, this does violate some of the basic ideas of encapsulation I mention in Chapter 3. That being said, in a few limited occasions, you do need variables accessible to all functions, although this is really not one of them. In Chapter 6, using objects enables me to get rid of this global reference.

Actually, the issues of scoping, especially global scoping, are more complex than this. Fortunately, global scoping is something you won’t have to be too concerned about until your programs become very complex, and you can find out about it at your leisure.

Variable scoping is all nicely illustrated in Figure 5-5.

```
typedef struct{
    float exchangeRate;
    double budget;
    double euroTransaction;
} budget;
budget vacationBudget;
int main (int argc, const char * argv[]){
    vacationBudget.exchangeRate = 1.2500;
    vacationBudget.budget = 1000.00;
    double numberDollars = 100;
    double numberEuros = 100;
    ...
    return 0;
}
```

## Unions

Unions allow the same portion of memory to be accessed by using different variable names and as (potentially) different types. I explain a little about them because you may come across them in other people’s code, but I won’t get into the topic too deeply because you are not likely to use them yourself.

While a union looks a lot like a struct, it is very different:

```
union theBudget {
    double budget;
    long long amountIWantToSpend;
} euroUnion;
```

Both budget and amountIWantToSpend occupy the same physical space in memory. This is illustrated in Figure 5-6. Its size is one of the largest elements in the declaration. Because both of them are referring to the same location in
