
- In-order: Handle a node between the children. This makes most sense for trees limited to two children per node.
- Breadth-first traversal runs across an entire generation before going to the next one. This needs to be implemented with a loop and a queue.
- A tree makes a convenient way of representing a parsed formula. The recursive parsing code written earlier can be easily modified to produce this structure. The tree structure allows much faster evaluation than reparsing the string.
- A binary search tree, BST, is an efficient structure for storing values when there is a complete ordering on some key type.
- Each node in a BST can have a left child and/or a right child.
- The key of the left child must be smaller than the key of the parent and the key of the right child must be greater than the key of the parent.
- Getting, adding, and removing from a balanced tree can all be done in O(log(n)) operations.
- A standard BST can degrade to a linked list. Such highly unbalanced trees give O(n) behavior.

## 29.4.2 Exercises

- 1. Test the relative speed of the recursive parsing evaluation method we wrote in the last chapter to that with the tree built in this chapter. Modify the code from the last chapter to include variables and call the function on a formula a sufficient number of times to see your machine pause. Repeat the same thing using the tree version from this chapter, but build one Formula object and do the evaluations with different variable values.

- 2. Add a method to the formula node that will return a simplified version of that node. Simplification should include the following:
  - Addition with zero simplifies to the other value.
  - Subtracting zero simplifies to the other value.
  - Multiplication by one simplifies to the other value.
  - Division by one simplifies to the other value.
  - Multiplication by zero simplifies to zero.
  - Division with a zero numerator simplifies to zero.
  - Any operation between two numbers can become a number with the result.

Write the code recursively so that the simplification happens after recursion when the stack pops back up so that when a node is simplified, it takes into account the simplified children.
For a bit of an extra challenge, you could try to identify other simplifications and implement them as well.

- 3. Add a method to the formula node that will return the derivative of that node. Given the operations we have, this should require little more than remembering the product rule and the quotient rule.

- 4. Combine exercises 2 and 3 so that you have a derivative method that simplifies the expression as far as possible.

- 5. Alter the == method of the TreeMap so that it is not recursive and only reassigns references when a child node actually changes. Make sure to test your code to insure that you have dealt with all possible cases. Once you feel confident it works, compare the complexity of the code and the execution speed to the recursive solution.

## 29.4.3 Projects

- 1. If you are writing a MUD, you should use a BST-based map for finding rooms by unique names.

- 2. If you are writing the web spider, make a site tree and display it graphically. Allow the user to specify what page to use as the root. Link in other pages so that depth is the minimum click count from the root. If a page can be reached in the same click count from the root, favor the one that occurred earlier in the page of lowest depth.

- 3. If you are writing a graphical game, use a BST-based map as a way for you to quickly look up or jump to different elements of your game.

- 4. If you are doing the math worksheet, this chapter provides you with the ability to parse your formulas to an evaluation tree, which can make processing a lot faster. You can also use the tree as a means of doing symbolic manipulation. You will want to have simplification for this to work, but you can easily write code to take the derivative of a tree and produce a new tree. With a bit more effort, you can write code to do anti-derivatives/indefinite integrals for some functions. Note that not all functions have anti-derivatives with a closed form so some things simply won't work. If you are looking for even more of a challenge, try to do symbolic definite integrals and simplify them in a way that makes reasonable sense.

- 5. The expression trees can also be used to good effect in a Photoshop® program. You can give the user the ability to make custom filters by specifying a function that is used to combine the colors in pixels around the current pixel. Given the number of pixels in any real image, this would have been unacceptably slow with our earlier String parsing evaluation. The tree-based evaluation makes it feasible. You can decide what syntax you will have the user use to specify different adjacent pixel Red, Green, Blue (RGB) values.

- 6. Fast evaluation of user-entered formulas also provides a significant benefit for the simulation workbench project. You can use custom forces to specify force functions for particle interactions, or as part of random number generation for discrete event simulations.

## Chapter 30

## Regular Expressions and Context-Free Parsers

- 30.1 Chomsky Grammars ........................ 759
- 30.1.1 Regular Grammars ...................... 761
- 30.1.2 Context-Free Grammars ................. 761
- 30.1.3 Context-Sensitive Grammars ............ 762
- 30.1.4 Recursively Enumerable Grammars ....... 762
- 30.2 Regular Expressions ..................... 762
- 30.2.1 Characters and Character Classes ...... 763
- 30.2.2 Logical Operators and Capturing Groups .................... 764
- 30.2.3 Greedy Quantifiers .................... 765
- 30.2.4 Boundary Requirements ................. 765
- 30.2.5 Using Regular Expressions in Code ..... 766
- 30.2.6 Drawback of Regular Expressions ....... 768
- 30.3 Context-Free Parsers .................... 768
- 30.3.1 Default Output ........................ 770
- 30.3.2 Specified Output ...................... 770
- 30.4 Project Integration ..................... 771
- 30.5 End of Chapter Material ................. 774
- 30.5.1 Summary of Concepts ................... 774
- 30.5.2 Exercises ............................. 775
- 30.5.3 Projects .............................. 776

Parsing text is a task that comes up in a lot of different programs, whether it is pulling data out of text files, dealing with user commands, evaluating formulas, or understanding programming languages, some form of processing is typically needed when dealing with text values. Our approach to this so far has been fairly ad hoc. When faced with a particular format of input, we have written specialized code to handle it. The one exception to this was using the built-in parser to deal with files that were formatted in Extensible Markup Language (XML). In this chapter we will learn about some of the formal approaches that computer scientists have developed to deal with parsing text. These will give you that ability to deal with more complex forms of text input in fairly easy, standard, and flexible ways.

### 30.1 Chomsky Grammars

Our discussion begins with the theoretical basis. The hierarchy of grammars that underpins what will be discussed in this chapter as well as a fair bit of the theory of languages in Computer Science appeared in an article written by the linguist Noam Chomsky and was co-developed by Marcel-Paul Schützenberger [4].

In a formal sense, a Chomsky grammar consists of four elements:

- a finite set of non-terminal symbols, typically denoted by capital letters,
- a finite set of terminal symbols, typically denoted by lowercase letters,
- a finite set of production rules, each of which has a left-hand side and a right-hand side that are composed of those symbols,
- a special non-terminal denoted as the start symbol, often the character S.

Each grammar defines a language that is all the strings of terminal symbols that can be generated by that grammar. The way a string is generated is that a section of the string matching the left-hand side of a production is converted to the right-hand side of that same production. At any time, any production can be selected for any symbol or sequence of symbols in the current string. This process continues until the string we are left with contains only terminal symbols.

To illustrate this, consider the grammar that has the set S, A, B as non-terminal symbols, with S as the start symbol, a, b as terminal symbols, and the following productions.

```
S -> AB
A -> aA
A -> a
B -> bB
B -> b
```

To see what language this grammar generates, we can run through a series of productions to generate one string.

| S | apply S -> AB |
| AB | apply A -> aA |
| aaB | apply A -> aA |
| aaAB | apply B -> bB |
| aaAbB | apply A -> a |
| aaabbB | apply B -> b |
| aaabb | |

If you play with this grammar for a little while, you should be able to see that the language it generates is one or more a symbols followed by one or more b symbols.

For the sake of brevity, when the same left-hand side can produce multiple different values on the right-hand side, it is common to list them on a single line using a single pipe, |, between them. This can shorten the above set of productions down to the following form.

```
S -> AB
A -> aA | a
B -> bB | b
```

While this is a very simple example, hopefully it gives you the idea of how these systems work. Anyone who completed the L-System projects in chapters 14 and 15 will find the Chomsky grammars to be somewhat familiar. L-Systems are a different type of grammar. The rules are slightly different, but the general ideas are very similar.

Perhaps the most interesting thing about these grammars, is that by limiting the complexity of productions in certain ways, one can subdivide all possible grammars into a hierarchy where each level in the hierarchy is fundamentally more powerful than the one below it. There are four specific levels of capability in the Chomsky hierarchy. We will look briefly at each of these in the following four subsections starting with the least powerful set of grammars.
