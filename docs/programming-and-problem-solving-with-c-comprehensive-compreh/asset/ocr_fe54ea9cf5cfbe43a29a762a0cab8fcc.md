Initialize the second set to hold the even numbers from 2 to 10.

b. Given the declarations in part (a), write statements to store their difference in the third set, and then output the contents of the third set. Does it matter whether you pass the first set or the second set as the first argument to the difference algorithm? That is, would the output differ if their places were reversed in the call?

c. Given the declarations in part (a), write statements to store the intersection of the first two sets in the third set and then output its contents.

d. Given the declarations in part (a), write statements to store the union of the first two sets in the third set and then output its contents.

10. a. Write the declaration for a map that associates values of type long int with values of type string. The long int will be the key (index), and the string will be its associated data. You can imagine this data structure as holding Social Security numbers (SSNs) and names.

b. Write a simple driver that inputs ten SSNs, with corresponding names, and stores them in the map declared in part (a). It should then allow the user to input an SSN, after which the matching name is output. Be sure that you handle cases of SSNs that aren't in the map.

c. Given the use of the map in part (b), explain why it is a better choice of data structure than an array indexed by the SSN.

11. a. Which STL algorithm would you use to search through a list?

b. If you want to convert a string to uppercase, which STL algorithm makes that task easier?

c. You want to rearrange the elements of list into random order. Which STL algorithm can take care of this task for you?

d. You want to search through a deque of int values, replacing every occurrence of 21 with 18. Which STL algorithm would be a good choice?

# Programming Problems

1. Write a program that will allow the user to evaluate postfix expressions. A postfix expression is an arithmetic expression where the operator occurs after the expression. For example, using infix notation we would add 4 and 5 using 4 + 5. In postfix notation we would arrange the operator to occur at the end: 4 5 +. A postfix expression can become arbitrarily complex such as 3 4 5 + - 2 *. This expression would be expressed using infix notation like this: