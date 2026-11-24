![](bbox=[0.215, 0.06, 0.46, 0.22])

As programs get larger and more complicated, the number of identifiers in a program increases. We invent function names, variable names, constant identifiers, and so on. Some of these identifiers we declare inside blocks. Other identifiers—function names, for example—we declare outside of any block. This chapter examines the C++ rules by which a function may access identifiers that are declared outside its own block. Using these rules, we return to the discussion of interface design that we began in Chapter 8.

Finally, we look at the second kind of subprogram provided by C++: the value-returning function. Unlike void functions, which return results (if any) through the parameter list, a value-returning function returns a single result—the function value—to the expression from which it was called. In this chapter, you learn how to write user-defined value-returning functions.

# ## 9.1 Scope of Identifiers

As we saw in Chapter 8, local variables are those declared inside a block, such as the body of a function. Recall that local variables cannot be accessed outside the block that contains them. The same access rule applies to declarations of named constants: Local constants may be accessed only in the block in which they are declared.

Any block—not just a function body—can contain variable and constant declarations. For example, this If statement contains a block that declares a local variable n:

```
if (alpha > 3)
{
    int n;          // n is defined here
    cin >> n;
    beta = beta + n;
}                   // n becomes undefined here
```

Like any other local variable, n cannot be accessed by any statement outside the block containing its declaration. It is defined for all statements that follow it within its block, and it is undefined outside of the block.

Scope. The region of program code where it is legal to reference (use) an identifier.

If we listed all the places from which an identifier could be accessed legally, we would describe that identifier's scope of visibility or scope of access, often just called its scope.

C++ defines several categories of scope for any identifier. We begin by describing three of these categories.

+   1. Class scope. This term refers to the data type called a class, which we mentioned briefly in Chapter 4. We will postpone our detailed discussion of class scope until Chapter 12.