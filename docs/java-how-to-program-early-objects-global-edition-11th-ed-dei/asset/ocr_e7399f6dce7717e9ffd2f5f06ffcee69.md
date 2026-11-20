n) inorder, preorder, postorder. o) -d p) class loader. q) -classpath or -cp, CLASSPATH.r) package declaration.

**21.2** It's possible to insert a node anywhere and remove a node from anywhere in a linked list. Nodes in a stack may be inserted only at the top of the stack and removed only from the top.

**21.3** A queue is a FIFO data structure—nodes may be inserted at the tail and deleted from the head. A stack is a LIFO data structure that has a single reference to the stack's top, where both insertion and deletion of nodes are performed.

+   **21.4** Answers for a) and b):
+   a) Classes allow us to create as many data structure objects as we wish.
+   b) Composition enables a class to reuse code by storing a reference to an instance of another class in a field. Public methods of the instance can be called by methods in the class that contains the reference.

**21.5** The inorder traversal is
11 18 19 28 32 40 44 49 69 71 72 83 92 97 99
The preorder traversal is
49 28 18 11 19 40 32 44 83 71 69 72 97 92 99
The postorder traversal is
11 19 18 32 44 40 28 69 72 71 92 99 97 83 49

# Exercises

+   **21.6** (Concatenating Lists) Write a program that concatenates two linked-list objects of characters. Class ListConcatenate should include a static method concatenate that takes references to both list objects as arguments and concatenates the second list to the first list.

+   **21.7** (Inserting into an Ordered List) Write a program that inserts 25 random integers from 0 to 100 in order into a linked-list object. For this exercise, you'll need to modify the List<T> class (Fig. 21.3) to maintain an ordered list. Name the new version of the class SortedList.

+   **21.8** (Merging Ordered Lists) Modify the SortedList class from Exercise 21.7 to include a merge method that can merge the SortedList it receives as an argument of the SortedList class that calls the method. Write an application to test method merge.

+   **21.9** (Break Point of Ascending Sort) Write an application that reads a list of integers and stores them in a linked list. Write a method that identifies and prints the position at which the list is no longer sorted in an increasing order of numbers.

+   **21.10** (Printing Numbers in Descending Order Using a Stack) Write a program that inputs six numbers in ascending order and uses a stack to print these numbers in descending order.

+   **21.11** (Palindrome Tester) Write a program that uses a stack to determine whether a string is a palindrome (i.e., the string is identified backward and forward). The program should ignore spaces and punctuation.

+   **21.12** (Infix-to-Postfix Converter) Stacks are used by compilers to help in the process of evaluating expressions and generating machine-language code. In this and the next exercise, we investigate how compilers evaluate arithmetic expressions consisting only of constants, operators and parentheses.
+   
+   Humans generally write expressions like 3 + 4 and 7 / 9 in which the operator (+ or / here) is written between its operands—this is called infix notation. Computers "prefer" postfix notation, in which the operator is written to the right of its two operands. The preceding infix expressions would appear in postfix notation as 3 4 + and 7 9 /, respectively.