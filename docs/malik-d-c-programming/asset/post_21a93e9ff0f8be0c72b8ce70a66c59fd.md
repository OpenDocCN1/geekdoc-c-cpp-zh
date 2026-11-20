
friend discover operator+(const discover&,
 const discover&); //Line 3

```
discover operator+(const discover& a,
 const discover& b) //Line 11
```

- 21. A reference to an object of the class istream.

- 23. Suppose that a class, temp, overloads the pre- and postincrement operator ++, and tempObj is an object of the class temp. Then, the statement ++tempObj; is compiled as tempObj.operator++();, and the statement tempObj++; is compiled as tempObj.operator++(0);. The dummy parameter distinguishes between the pre- and post-increment operator functions. Similar conventions for the pre- and post-increment operators.

- 25. None.

- 27. One.

- 29. The answer to this question is available at the Web site accompanying this book.

- 31. When the class has pointer data members.

- 33. Error in Line 4. A template instantiation can be for only a built-in type or a user-defined type. The word "type" between the angular brackets must be replaced either with a built-in type or a user-defined type.

- 35. a. 12 b. Sunny Day

```
template <class Type>
void swap(Type &x, Type &y)
{
    Type temp;
    temp = x;
    x = y;
    y = temp;
}
```

## Chapter 14

- 1. a: false; b: true; c: true; d: false; e: true; f: false; g: false; h: true; i: false; j: true; k: false; l: true; m: false

- 3. The program will terminate with an error message.

- 5. If an exception is thrown in a try block, the remaining statements in that try block are ignored. The program searches the catch blocks in the order that they appear after the try block and looks for an appropriate exception handler. If the type of thrown exception matches the parameter type in one of the catch blocks, the code of that catch block executes, and the remaining catch blocks after this catch block are ignored.

- 7. At most one.

- 9. throw expression; where expression is a constant value, variable, or object.

- 11. The catch block has no associated try block, that is, the catch block does not follow any try block. Also, the try block has no associated catch block, that is, there is no catch block that follows the try block. The cout statement just before the catch block disassociates the catch block from the try block. The correct code is:

```
double radius;

try
{
    cout << "Enter the radius: ";
    cin >> radius;
    cout << endl;

    if (radius < 0.0)
        throw radius;

    cout << "Area: " << 3.1416 * radius * radius << endl;
}
catch (double x)
{
    cout << "Negative radius: " << x << endl;
}
```

- 13. a. Leaving the try block.
   b. Current balance: 975 Balance must be greater than 1000.00
   c. Current balance: -2000 Balance must be greater than 1000.00

- 15. a. Entering the try block. Exception: Lower limit violation. After the catch block
   b. Entering the try block. Exception: 0 After the catch block
   c. Entering the try block. Exiting the try block. After the catch block.
   d. Entering the try block. Exception: 0 After the catch block

- 17. invalid_argument.

- 19. A throw statement.

- 21. (Assume that the definition of the class tornadoException is in the header file tornadoException.h.)

```
#include <iostream>
#include "tornadoException.h"

using namespace std;

int main()
{
   int miles;
   try
   {
      cout << "Enter the miles: ";
      cin >> miles;
      cout << endl;
      if (miles < 5)
         throw tornadoException();
      else
         throw tornadoException(miles);
   }
   catch (tornadoException tE)
   {
      cout << tE.what() << endl;
   }
   return 0;
}
```

- 23. A function specifies the exceptions it throws in its heading using the throw clause.

- 25. (1) Do nothing; (2) Partially process the exception and throw the same exception or a new exception; (3) Throw a new exception.

## Chapter 15

- 1. a. true; b. true; c. false; d. false; e. false; f. false; g. true; h. true

- 3. The case in which the solution is defined in terms of smaller versions of itself.

- 5. A function that calls another function and eventually results in the original function call is said to be indirectly recursive.

- 7. a. The statements in Lines 2 and 3.
   b. The statements in Lines 4 and 5.
   c. Any nonpositive integer.
   d. It is a valid call. The value of mystery(0) is 0.
   e. It is an invalid call. It will result in infinite recursion.
   f. It is a valid call. The value of mystery(-3) is 6.

- 9. a. 8 5 2 b. 7 c. 6 3 d. -85

- 11. a. It does not produce any output.
   b. 5 6 7 8 9
   c. It does not produce any output.
   d. It does not produce any output.

- 13. a. 2; b. 3; c. 5; d. 21

- 15. a. 10 b. 21 c. -23 d. 2 e. -56

- 17.
```
multiply(m, n) = \begin{cases} 0 & \text{if } n = 0 \\ m & \text{if } n = 1 \\ m + multiply(m, n - 1) & \text{otherwise} \end{cases}
```

The base cases are when n = 0 or n = 1. The general case is specified by the option otherwise.

## Chapter 16

- 1. a. true; b. false; c. false; d. false; e. false; f. true; g. true; h. false; i. false; j. true; k. true; l. false; m. false; n. true

- 3. nullptr

- 5. Before deletion, the link field of the third node stores the address of the fourth node. After deletion, the link field of the third node will store the address of the next node, which is the old fifth node. If there was no fifth node, then after deletion, the link field will store the value nullptr. Therefore, after deletion, the link field of the third node is changed. So a pointer to the third node is needed.

- 7. a. false; b. true; c. true; d. true; e. true

- 9. a. current->link->info = 52;
   b. current = temp->link;
   c. trail = current->link;
   d. temp = nullptr;
   e. temp->link->link->link->info = 36;
   f. while (current->info != 10)
      current = current->link;

- 11. a. while (current != nullptr)
         current = current->link;
     b. temp = new nodeType;
         temp->info = 68;
         temp->link = last;
         trail->link = temp;
     c. delete last;
         trail->link = nullptr;
         last = trail;
     d. trail = temp->link;
         temp->link = trail->link;
         delete trail;

- 13. After the execution of the statement in Line 5, `trail` is `nullptr`, so `trail->info` does not exist. This code will result in a run-time error.

- 15. 33 62 28

- 17. nodeType *head, *p, *q;
head = new nodeType;
head->info = 72;
head->link = nullptr;
p = new nodeType;
p->info = 43;
p->link = head;
head = p;
p = head->link;
q = new nodeType;
q->info = 8;
q->link = nullptr;
p->link = q;
p = new nodeType;
q = new nodeType;
q->info = 12;
q->link = p;
head->link = q;

p = head;
while (p != nullptr)
{
   cout << p->info << " ";
   p = p->link;
}
cout << endl;

The output of this code is: 43 12 72 8

- 19. a. The function begin returns an iterator to the first node of a linked list.
   b. The function end returns an iterator one past the last node of a linked list.

- 21. The item to be deleted is not in the list.
88 72 36 26 48 45

- 23. The answer to this question is available at the Web site accompanying this book.

- 25. The answer to this question is available at the Web site accompanying this book.

## Chapter 17

- 1. a. true; b. false; c. false; d. true; e. false; f. true; g. false; h. false; i. true; j. false; k. true; l. false; m. false; n. false

- 3. 4

- 5. 13 5 12
num1 = 15
num2 = 21

- 7. secretNum = 226

- 9. a. 40 b. 11 c. 2 d. 70

- 11. a. (x + y) * z - w
   b. x * y / z + w
   c. x * (y + z) - w

- 13. 1 16 27 16 5

- 15. If the stack is nonempty, the statement stack.top(); returns the top element of the stack, and the statement stack.pop(); removes the top element of the stack.

```
17. template <class elemType>
elemType second(stackType<elemType> stack)
{
elemType temp1, temp2;
if (stack.isEmptyStack())
{
cout << "Stack is empty." << endl;
exit(0); //terminate the program
}
temp1 = stack.top();
stack.pop();
if (stack.isEmptyStack())
{
cout << "Stack has only one element." << endl;
exit(0); //terminate the program
}
temp2 = stack.top();
stack.push(temp1);
}
return temp2;
```

- 19. 48 72 0 15
stack: 36
queue: 0 88 10 52 67

- 21. a. queueFront = 50; queueRear = 0.
   b. queueFront = 51; queueRear = 99.
