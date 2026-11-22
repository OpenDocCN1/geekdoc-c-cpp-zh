You can modify the return type of the function with the following changes:

```
SQL> CREATE OR REPLACE FUNCTION add_avatar
2   ( pv_avatar_name VARCHAR2 ) RETURN NUMBER IS
   ...
6   lv_retval   NUMBER := 0;
7   BEGIN
   ...
13   /* Reset return value to true for complete. */
14   lv_retval := 1;
15   RETURN lv_retval;
16   END;
17   /
```

Line 2 changes the return type of the function to a NUMBER. Line 6 sets the initial value of the local return variable to 0, which typically indicates a false value. Line 14 resets it to 1, which serves as our true value.

You can now call the altered pessimistic function from a SQL SELECT statement, like this:

```
SQL> SELECT CASE
2          WHEN add_avatar('Firebender') = 1 THEN 'Success' ELSE 'Failure'
3       FROM   DUAL
4       /
```

Line 2 returns the Success string after inserting the Firebender value. This is a very powerful feature of autonomous functions, and becomes more powerful when you enclose a query like this in a view.

# Recursive Functions

Using recursive functions is a useful tool for solving some complex problems, such as advanced parsing. A recursive function calls one or more copies of itself to resolve a problem by converging on a result. Recursive functions look backward in time, whereas nonrecursive functions look forward in time. Recursive functions are a specialized form of pass-by-value functions.

Nonrecursive programs take some parameters and begin processing, often in a loop, until they achieve a result. This means they start with something and work with it until they find a result by applying a set of rules or evaluations. This means nonrecursive programs solve problems moving forward in time.

Recursive functions have a base case and a recursive case. The base case is the anticipated result. The recursive case applies a formula that includes one or more calls back to the same function. One recursive call is known as a linear or straight-line recursion. Recursive cases that make two or more recursive calls are nonlinear. Linear recursion is much faster than nonlinear recursion, and the more recursive calls, the higher the processing costs. Recursive functions use the recursive case only when the base case isn’t met. A result is found when a recursive function call returns the base case value. This means recursive program units solve problems moving backward in time, or one recursion after another.