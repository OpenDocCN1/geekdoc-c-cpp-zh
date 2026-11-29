
let $url := fn:lower-case($name) => fn:replace("\\W+", "-")
return $url

In this rewritten expression, we immediately pass the value of the lower-cased name on to the `fn:replace()` function. The arrow operator automatically supplies the result of the previous expression as the first argument of the new expression, so the receiving function takes one fewer argument. (Notice that `fn:replace()` took its usual three arguments above, but only two here in the arrow operator case.) Imagine how much cleaner a complex transformation would look with each step separated by the arrow operator, in comparison to the alternatives above, with multiple `let` clauses, redefined variables, or nested sets of parentheses.

In this section we showed how the immutability of variables works in practice in XQuery and introduced the arrow operator as an elegant method to improve readability and reduce the likelihood of errors. At first, writing code without being able to change the value of variables might seem like an onerous restriction. However, you'll find as you build longer and more complex programs that your code is easier to read, maintain, and update. You don't need to worry that code somewhere else in the program has changed the value or meaning of your variable. By consistently using variable names as identifiers for values, you'll avoid the kind of "spaghetti" code that bedevils beginner programmers in other languages, where changing something in one place winds up producing a hard-to-untangle set of changes in many other places.

## 8.2 Maps

Imperative languages rely heavily on changing variables because they are employed to encode the state of programs. By state, we mean all the values of variables at a particular step or stage of the program. In an imperative program, these variables record interim information like whether a button has been clicked or how many times a loop has completed.

Let's take a quick look at how this happens in practice. We'll draw on an example from JavaScript, a popular programming language for the web.

Let's imagine that we'd like to write a JavaScript program to count out eggs until we reach half a dozen. You might write that program as follows:

```javascript
var eggs = 0;

for (i = 0; i < 6; i++)
{
    eggs = eggs + 1;
    console.log(eggs + " eggs");
}
```

This program initializes a variable—eggs—and then assigns it a value of zero. We then set up a for loop. Inside the parentheses of that statement, we initialize a counter variable, provide a condition to determine whether the loop should continue or terminate, then increment the counter. The for statement then loops half a dozen times, adding one to the value of eggs and printing its output on the console, only stopping when the counter variable i has a value of six.

As you see, procedural programming works by updating the values of its variables as the program moves along. So, if you terminated this program somewhere in the middle, you'd be able to inspect its state and see exactly where you left off by examining the interim values of eggs and i, respectively. The state of the program changes from statement to statement all along the way.

How might we achieve this same effect in XQuery, since its variables are immutable? We could use a for clause in a FLWOR expression.4

```xquery
xquery version "3.1";

for $egg in 1 to 6
return $egg || " eggs"
```

The for clause of the FLWOR expression relieves us of any need for a counter (like the i in our JavaScript example above) to carry out the logic of our program.5 The sub-expression 1 to 6 resolves to the sequence (1, 2, 3, 4, 5, 6). Technically, this sequence is known as the binding sequence. The FLWOR expression iterates through this sequence, binding $egg to the current item in each iteration, and appending the string " eggs" to each item. You might wonder how this squares with our discussion of immutable variables above; isn't the value of $egg changing here six times? No, as we recall from our discussion of tuple streams in the section on windowing in chapter seven, the for clause produces a tuple stream:

| Tuple Number | Tuple |
|---|---|
| 1 | ($egg = 1) |
| 2 | ($egg = 2) |
| 3 | ($egg = 3) |
| 4 | ($egg = 4) |
| 5 | ($egg = 5) |
| 6 | ($egg = 6) |

The variable on the left-hand side of the for clause's in operator (in this case, $egg) is bound iteratively to each value in the binding sequence to produce the tuple stream.

Now that we understand the underlying mechanism of FLWOR clauses and tuples, by means of this basic task of counting eggs, let's explore another method of achieving the same outcome—producing the same output as the JavaScript example above—more concisely than the FLWOR clause method, by using what is termed a map in functional programming. In chapter seven, we introduced a data structure that was also called a map in the context of maps and arrays. In this chapter, though, we are using map to describe a generic approach to transforming sequences in XQuery. Indeed, this is the more common use of the term map in functional programming languages. At its simplest, a map takes a sequence of items and applies some function to each item in turn. Here, we'll explore some of the ways for doing this.

The first way to map a function onto a sequence of items is to use the reassuringly titled simple map operator (!). The simple map operator applies the function on its right to the items in the sequence on its left.

Here's a practical example:

```xquery
xquery version "3.1";

("PLEASE", "DO", "NOT", "SHOUT") ! fn:lower-case(.)
```

If you try out this example, you'll see that it produces a new sequence that is identical in every way to the original sequence, but with words in lower case, rather than upper case. In this expression, the period (.) represents the current item in the sequence, so we use it as the argument for the fn:lower-case() function.

| Item (.) | Result |
|---|---|
| "PLEASE" | "please" |
| "DO" | "do" |
| "NOT" | "not" |
| "SHOUT" | "shout" |

We can use the simple map operator to produce an equivalent program in XQuery to our half-dozen egg example above. Note how succinct the example below looks in comparison to our previous approach (which used the FLWOR expression).

```xquery
(1 to 6) ! (. || " eggs")
```

There's a lot happening in this one line, so it might help to unpack it a little. This program generates a sequence from 1 to 6 and, for each number in that sequence, concatenates the string value of the number with the phrase " eggs". Here's how we might imagine an XQuery interpreter performing those steps:

- First, it resolves the sub-expression (1 to 6) into a sequence: (1, 2, 3, 4, 5, 6).
- Next, it applies the simple map operator, which substitutes the . for each number in the sequence in turn. Hence, it produces a sequence of sub-expressions like this:

```
(
 1 || " eggs",
 2 || " eggs",
 3 || " eggs",
 4 || " eggs",
 5 || " eggs",
 6 || " eggs"
)
```

- Now it applies the concatenation operator ( || ) to add the phrase " eggs" to each number in the sequence. In the process, the numbers are implicitly converted into strings.
- The processor returns the final sequence, as follows:

```
(
 "1 eggs",
 "2 eggs",
 "3 eggs",
 "4 eggs",
 "5 eggs",
 "6 eggs"
)
```

Notice how we computed this expression. We resolved the value of the various sub-expressions to reach the value of the expression as a whole. This reinforces our refrain about functional programming: expressions always evaluate to a value, and values and expressions are completely substitutable. By using a FLWOR expression or the simple map operator, there's no need to capture the state of the program in a counter variable as you would in imperative languages.

This exercise also illustrates that you can often perform the same task in different ways with XQuery. In this example, the simple map operator produced the same results as the FLWOR expression, but with fewer keystrokes and less overhead (no tuple streams were harmed in the making of the simple map operator example). However, substituting the simple map operator for a FLWOR expression as we did here only works
