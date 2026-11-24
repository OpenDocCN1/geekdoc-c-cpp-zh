
9. a. Which aspect of vector does deque implement?
b. Which aspect of list does deque implement?
c. What happens to a deque when the clear operation is called?
d. What happens to a deque when the erase operation is called?

10. a. What are the five operations provided by stack?
b. What are the six operations provided by queue?

11. a. What is the difference between the size and capacity of a vector?
b. How does the vector at operator differ from the [] operator?
c. When would you use the reserve operation with a vector?

12. a. For map and set, what is returned by the upper_bound operation?
b. Which primary capability does a map add to those of the set?
c. Name three set-theoretic operations from the STL algorithms library.
d. You want a data structure that keeps track of whether shareholders are present at a corporate meeting. Would you choose a map or a set? Explain.

## Programming Warm-Up Exercises

1. Given the following vector initialization:
```cpp
int fill[] = {1,2,3,4,5,6,7,8,9,10};
vector<int> ex1(fill, fill+sizeof(fill)/sizeof(int));
```

What is output by each of the following code segments?

```cpp
a. cout << ex1.size() << " " << ex1.front() << " " << ex1.back();
b. cout << ex1[3] << " " << ex1[5] << " " << ex1[9];
c. ex1.erase(ex1.begin()+4);
   cout << ex1[3] << " " << ex1[4] << " " << ex1[5];
d. vector<int>::iterator iter1;
   ex1.erase(ex1.begin());
   for ( i = ex1.begin()+2; i != ex1.end(); i++ )
      cout << " " << *iter1;
```

2. Given the following list initialization:
```cpp
int fill[] = {12,15,7,42,43,9,11,52,30,10};
list<int> ex2(fill, fill+sizeof(fill)/sizeof(int));
```

What is output by each of the following code segments?

```cpp
a. cout << ex2.size() << " " << ex2.front() << " " << ex2.back();
b. cout << *ex2.begin() << " " << *(--ex2.end()) << " "
   << *ex2.rbegin() << " " << *(--ex2.rend());
c. ex2.insert(++ex2.begin(), 99);
   ex2.pop_back();
   cout << *ex2.begin();
d. list<int>::iterator i = ex2.begin();
   while (i != ex2.end())
   if (*i%2 == 0)
   i = ex2.erase(i);
   else
   ++i;
   for (i = ex2.begin(); i != ex2.end(); i++)
   cout << *i << endl;
e. list<int>::iterator i = 1;
   ex2.sort();
   for (i = ++(++ex2.begin()); i != ex2.end(); i++)
   cout << *i << endl;
```

3. Given the following deque initialization:
```cpp
int fill[] = {27,16,81,42,22,75,3,49,12,3,7,2,4};
deque<int> ex3(fill, fill+sizeof(fill)/sizeof(int));
```

What is output by each of the following code segments?

- a. `cout << ex3.size() << " " << ex3.front() << " " << ex3.back();`
- b. `cout << *ex3.begin() << " " << *(--ex3.end()) << " "`
   `<< *ex3.rbegin() << " " << *(--ex3.rend());`
- c. `cout << ex3[2] << " " << ex3[6] << " " << ex3[8];`
- d. `ex3.erase(ex3.begin()+4);`
   `cout << ex3[3] << " " << ex3[4] << " " << ex3[5];`
- e. `ex3.insert(++ex3.begin(), 99);`
   `ex3.pop_back();`
   `cout << *ex3.begin();`
- f. `deque<int>::iterator i = ex3.begin();`
   `while (i != ex3.end())`
   `if (*i%2 == 1)`
   `i = ex3.erase(i);`
   `else`
   `++i;`
   `for (i = ex3.begin(); i != ex3.end(); i++)`
   `cout << *i << endl;`

4. Given the following list initialization:
```cpp
int fill[] = {1,2,3,4,5};
list<int> ex4(fill, fill+sizeof(fill)/sizeof(int));
```

What is wrong with the following statement?

```cpp
cout << *ex4.rend() << endl;
```

5. Given the following stack operations:
```cpp
stack<char> ex5;
ex5.push('a'); ex5.push('h'); ex5.push('c');
while (!ex5.empty())
{ cout << ex5.front(); ex5.pop(); }
```

What is output?

6. Given the following queue operations:
```cpp
queue<string> ex6;
ex6.push("Co"); ex6.push("nt"); ex6.push("ai"); ex6.push("ner");
while (!ex6.empty())
{ cout << ex6.top(); ex6.pop(); }
```

What is output?

7. Given the following priority_queue operations:
```cpp
priority_queue<float> ex7;
ex7.push(1.8); ex7.push(5.2); ex7.push(3.4); ex7.push(6.7);
while (!ex7.empty())
{ cout << ex7.top() << " "; ex7.pop(); }
```

What is output?

8. a. Write the declaration for a vector of int values, initialized to the numbers 1 through 10. You will need to define an array as part of the initialization process.

b. Write the declaration for an empty deque of int values.

c. Write statements that twice copy the contents of the vector declared in part (a) into the deque declared in part (b). The first time, the elements should be pushed in order at the back of the deque; the second time, they should be pushed at the front so that they are in reverse order within the deque. Afterward, the values of front and back, as applied to the deque, should both be 10, and the size of the deque should be 20.

d. Assuming the operations in part (c) have been performed, write statements to output the size of the deque, its first and last elements, and the values in locations 9 and 10.

e. Assuming the operations in part (c) have been performed, write a loop that pops an element from both ends of the deque on each iteration and outputs these values in two columns. The loop terminates when the deque is empty.

9. a. Write the declarations for three set containers that can hold int values. Initialize the first set to hold the odd numbers in the range 1 through 9.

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

## Programming Problems

1. Write a program that will allow the user to evaluate postfix expressions. A postfix expression is an arithmetic expression where the operator occurs after the expression. For example, using infix notation we would add 4 and 5 using 4 + 5. In postfix notation we would arrange the operator to occur at the end: 4 5 +. A postfix expression can become arbitrarily complex such as 3 4 5 + - 2 *. This expression would be expressed using infix notation like this:

((4 + 5) - 3) * 2. As you can see, the postfix form does not require parentheses because the order of operations is made explicit. It turns out that evaluating postfix expressions is quite easy when combined with a stack data structure. We read a postfix expression from left to right pushing values onto the stack when a number is encountered and popping numbers from the stack when an operator is encountered. For example, the expression 4 5 + would require the following operations: 1. Push 4 onto the stack.

- 2. Push 5 onto the stack.

- 3. Pop the top two values of the stack, add them, and then push the result back onto the stack.

Your program should support the basic arithmetic operators such as +, -, *, and / for addition, subtraction, multiplication, and division. It should also provide the operator ^ that pops the top value off the stack and prints it to the console.

2. Extend Problem 1 above to allow multiline postfix expressions that may include variables. For example, we would like to evaluate the following postfix expression:

```
$ 4 5 + X
$ X 3 *
^ X
```

The result of evaluating these expressions would be the value 27 printed to the console. You should continue to use a stack to implement your postfix evaluator. To implement variables you should use the map data structure from the STL to map variable names (e.g., X) to integer values. You should extend your postfix evaluator to support variables such that when a variable is encountered from the input it should pop the current value off the top of the stack and associate it with that variable in the map. If the variable is preceded by a '$' the postfix evaluator should simply retrieve the variable's associated value from the map and push it onto the stack. You should use exceptions to handle erroneous input from the user.

3. You are registering people for a campus club that charges dues. New members receive a discount, and returning members pay the full fee. You have a file that contains the ID numbers (which are integers) of existing members, and a file containing the ID numbers for people who have signed up for this year. Write an application that determines which of the people who have signed up for this year are new members and which are returning members. The application should combine the two files so that there are no duplicates and write the result out as a new file of existing members. It
