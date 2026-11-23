performing a single operation. The task, then, is to seek out statements that can be combined in order to decrease the execution time of the overall script. To do so, you can look for several patterns.

# Multiple Variable Declarations

One area in which developers tend to create too many statements is in the declaration of multiple variables. It’s quite common to see code declaring multiple variables using multiple `var` statements, such as the following:

```
```javascript
//four statements - wasteful
var count = 5;
var color = "blue";
var values = [1,2,3];
var now = new Date();
```
```

In strongly typed languages, variables of different data types must be declared in separate statements. In JavaScript, however, all variables can be declared using a single `var` statement. The preceding code can be rewritten as follows:

```
```javascript
//one statement
var count = 5,
    color = "blue",
    values = [1,2,3],
    now = new Date();
```
```

Here, the variable declarations use a single `var` statement and are separated by commas. This is an optimization that is easy to make in most cases and performs much faster than declaring each variable separately.

# Insert Iterative Values

Any time you are using an iterative value (that is, a value that is being incremented or decremented at various locations), combine statements whenever possible. Consider the following code snippet:

```
```javascript
var name = values[i];
i++;
```
```

Each of the two preceding statements has a single purpose: the first retrieves a value from `values` and stores it in `name`; the second increments the variable `i`. These can be combined into a single statement by inserting the iterative value into the first statement, as shown here:

```
```javascript
var name = values[i++];
```
```

This single statement accomplishes the same thing as the previous two statements. Because the increment operator is postfix, the value of `i` isn’t incremented until after the rest of the statement executes. Whenever you have a similar situation, try to insert the iterative value into the last statement that uses it.