
```
(define (foo x y)                 ; function name followed by parameters
  (+ (abs (+ x 5))               ; the first operand of + is abs function
    (max (abs (+ x 5))             ; the second operand of + is max function
      (square (+ y 10.5))            ; the second operand of max is square
    )
  )
)
(print (foo a b))               ; the main function will return a value
```

The syntax of the Scheme program is straightforward. Every operation or expression consists strictly of a list in prefix notation:

```
(operator operand ... operand)
```

where the first element is always the operator (e.g., +, abs, square, max), followed by the list of operands. Each operand can be either a value or a function that returns a value.

Now you are in a good position to understand the Scheme program. A careful comparison between the two programs will confirm the approaches used in the functional program: No memory is available to store the intermediate values; intermediate values must be passed to another function immediately; every function returns a value; a function can be placed in any place where a value is expected. Having understood these differences, your imperative programming experience can now be positively used in writing functional programs.

## 4.2 Prefix notation

We can represent mathematical operations and expressions in three different notations: infix, prefix, and postfix. Table 4.1 shows examples of these notations:

| Infix | Prefix | Prefix with parentheses | Postfix |
| :--- | :--- | :--- | :--- |
| 3 + 4 | + 3 4 | (+ 3 4) | 3 4 + |
| (3 + 4) * 5 + 6 | + + * 3 4 5 6 | (+ (* (+ 3 4) 5) 6) | 3 4 + 5 * 6 + |
| 45 max 29 | max 45 29 | (max 45 29) | 45 29 max |

Table 4.1. Different representations of mathematical expressions.

Infix notation was invented in the 1920s by the Polish mathematician Jan Lukasiewicz and it is thus also known as Polish notation. The postfix notation is also called reverse Polish notation. Although infix notation is easier for humans to use, Scheme language uses prefix notation with parentheses for all expressions. The reasons for this decision are:

- We can consistently use prefix notation to represent unary, binary, and multi-operand operations, for example, unary: (- 3), binary: (+ 3 4), and multi-operand: (max 3 4 5 6 7), while infix notation can represent only binary operations.
- Prefix notation is a parenthesis-free notation. Although parentheses in the expression help to understand the order of evaluation, they are not necessary for prefix notation to define the order of the evaluation. On the other hand, infix notation has to rely on the parentheses to define the order of evaluation.
- Expressions in prefix notation are easier to execute on a stack-based computer architecture.

A mathematical expression can also be represented as a rooted tree. A **rooted tree** is a directed tree with a unique **root node**, and there is a **path** from the root to any other node. A **directed tree** is a **directed graph** in which there is at most one path between any pair of nodes. The prefix, infix, and postfix notations can be obtained via traversing the tree, which is the process of inspecting the nodes of the tree. There are three common ways of tree traversing: preorder, inorder, and postorder.

**Preorder traversing**: The root node of a (sub) tree is visited first, its leftmost subtree is then visited, and finally the rightmost tree is visited. Preorder traversing can be applied to any rooted tree.

**Inorder traversing**: The left subtree is visited first, then the root node of the (sub) tree, and finally, the right subtree is visited. Inorder traversing is defined only for binary trees.

A **binary tree** is a tree in which each node has at most two child nodes.

**Postorder traversing**: Starting from the leftmost subtree, then the rightmost subtree, and finally, the root node. Postorder traversing can be applied to any rooted tree.

Figure 4.1 shows a binary tree representing a mathematical expression with binary operations.

![](img/2d62ff58ee858b9744f03ead2bbceaf2_258_0.png)

Figure 4.1. Tree representation of a mathematical expression.

If we traverse the tree in the three orders—prefix, infix, and postfix—and print the value of the node when we visit a node, the following expressions will be printed:

### Preorder:

```
*x**+abc
```

The printed sequence is the prefix notation of the expression represented by the binary tree.

### Inorder:

```
x*a*b + c {infix notation}
```

The printed sequence is an incorrect infix notation of the expression, because parentheses are necessary in infix notation. We have to apply a more complex algorithm to print the infix notation with correct parentheses. The correct infix notation of the expression represented in the tree should be

```
(x*(a*b + c))
```

### Postorder:

```
xab*c++ {postfix notation}
```

The printed sequence is the postfix notation of the expression represented by the binary tree.

Note that expressions in prefix and postfix notations are free of parentheses: The order of computation is specified by the sequence of symbols only. They can be calculated easily on a stack-based processor. For example, one simple algorithm of calculating an expression in prefix is as follows:

- (1) The expression is scanned (read) from right to left;
- (2) If a parenthesis character "(" or ")" is scanned, simply ignore it and continue to scan the next character;
- (3) If a variable or a value is scanned, push it onto the stack;
- (4) If an operator (a symbol representing an operation) is scanned, the appropriate number (in the example above, the number is 2) of variables is popped out from the stack, and the operation applied to them;
- (5) The result of the operation is pushed back onto the stack;
- (6) The scan of the expression continues;
- (7) After the expression has been completely scanned, the result is the only item left in the stack.

For example, if we evaluate the expression (- 5 (+ a b c)) on a stack-based processor, we start from the rightmost parenthesis and stop at the leftmost parenthesis, as shown in Figure 4.2.

![](img/2d62ff58ee858b9744f03ead2bbceaf2_259_0.png)

Figure 4.2. Expression processed and the stack maps during processing.

The first stack map is the initial stack status. Following the algorithm above, parentheses are ignored and characters c, b, and a are pushed onto the stack (stack map 2 through 4). The operator * is scanned, a and b are popped out, multiplied and pushed back onto the stack (stack map 5). Then the operator + is scanned, the values of "a*b" and c are popped out, added, and pushed back onto the stack (stack map 6). Next, 5 is pushed onto the stack (stack map 7), and, finally, the operator - is scanned, the values of "a*b+c" and 5 are popped out, subtracted, and pushed back onto the stack (stack map 8).

## 4.3 Basic Scheme terminology

This section introduces basic terminology used in this chapter.

**Primitive:** A primitive is a predefined operation in Scheme. These operations cannot or do not need to be defined in terms of anything simpler. When we use a Scheme environment, we, in fact, use the set of primitives to build our applications. For example, the following operations are examples of the primitives:

```
(+ 3 6)
(<= 2 5)
(sqrt 32)
(number? 45)
(symbol? "x")
(append "abc" "123")
```

In the rest of the chapter, we will see many more Scheme primitives.

**Form:** Anything that you ask Scheme to evaluate is a form. The answer (return value) to a form is the **value** of the form. For example:

```
(+ 3 6)
(+ (* 4 6))
(twoscomplement '(1 0 0 1 1 0))
```

**Procedure:** Procedure is a user-defined new primitive operation using the keyword `define`. A procedure always returns a value when it is evaluated.

**Function:** In Scheme, there is no function. The term *function* is used only in its general meaning, say, a mathematical function. A *procedure* in Scheme has the same meaning as the *function* in C/C++.

Keyword **define**: It is used to create a named form (named constant or named **procedure**). In other words, it associates a form with a name. A complete definition consists of parts: (1) the keyword `define`, (2) the name to be defined, (3) any form that gives a value. For example:

```
(define size 100)   ; named constant
(define x (* 5 6))   ; named operation
(define (addl x) (+ x 1))   ; named procedure, where x is the parameter
```

Keyword **define-macro**: It is used in the same way as define is used, except that it introduces a macro, instead of a procedure. For example:

```
(define-macro (addl x) (+ x 1))   ; define a macro, where x is the parameter
```

Keyword **lambda**: It is a keyword used to define an **unnamed procedure**. For example:

```
(define (addl x) (+ x 1))   ; named procedure, where x is the parameter
((lambda (x) (+ x 1)) 7)   ; unnamed procedure performing x+1 = 7+1
((lambda (x y) (+ x y)) 4 5)   ; unnamed procedure performing x+y = 4+5
```

Since an unnamed procedure is a form, we can associate an unnamed procedure with a name, thus introducing another way of defining a named procedure as shown in the examples below:

```
(define (addl x) (+ x 1))   ; define named procedure without using lambda
(define (f x y) (+ x y))   ; define named procedure without using lambda
(define addl (lambda (x) (+ x 1)))   ; define named procedure using lambda
(define f (lambda (x y) (+ x y)))   ; define named procedure using lambda
```

As we can see from these examples, we can define a named procedure using or without using lambda. The two ways of definition are equivalent.
