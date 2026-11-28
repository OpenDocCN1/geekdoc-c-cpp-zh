

## Chapter 14

- 1. Indirect recursion. There are more function calls to keep up with.
- 3. When the problem is more easily solved with recursion, and the recursive calls do not repeatedly solve the same subproblems.
- 5. direct
- 7. A) 55
   B) ********
      ************
      ************
      ************
      ************
      *********
      *******
      ****
      **
      *
   C) cvE dna madA

## Chapter 15

- 1. abstract class
- 3. abstract
- 5. compile
- 7. polymorphism
- 9. Inheritance
- 11. Inheritance
- 13. yes
- 15. yes
- 17. pAnimal = new Dog; pDog = static_cast<Dog *>(pAnimal);
- 19. A pure virtual function cannot have a body, and the function myFun has no return type.

## Chapter 16

- 1. throw point
- 3. catch
- 5. template prefix
- 7. vector, list, or any sequence container
- 9. iterators

11. This solution uses recursion to perform the reversal. It needs the inclusion of the STL algorithm header file to allow use of swap.

```cpp
template<class T>
void reverse(T arr[ ], int size)
{
    if (size > 2)
    {
        swap(arr[0], arr[size-1]);
        reverse(arr+1, size-2);
    }
}
```

13. The string of characters stored in the array will be reversed.

- 15. A) The try block must appear before the catch block.
- B) The cout statement should not appear between the try and catch blocks.
- C) The return statement should read return number * number;
- D) The type parameter, T, is not used.
- E) The type parameter, T2 is not used.
- F) The declaration should read SimpleVector<int> array(25);
- G) The statement should read cout << valueSet[2] << endl;

## Chapter 17

- 1. head pointer
- 3. NULL or 0
- 5. Inserting
- 7. circular

```cpp
9. void printFirst(ListNode *ptr)
{
    if (!ptr) { cout << "Error"; exit(1);}
    cout << ptr->value;
}
```

```cpp
11. double lastValue(ListNode *ptr)
{
    if (!ptr) { cout << "Error"; exit(1);}
    if (ptr->next == NULL)
        return ptr->value;
    else
        return lastValue(ptr->next);
}
```

```cpp
13. ListNode *ListConcat(ListNode *list1, ListNode *list2)
{
    if (list1 == NULL)
        return list2;
    // Concatenate list2 to end of list1
    ListNode *ptr = list1;
    while (ptr->next != NULL)
        ptr = ptr->next;
    ptr->next = list2;
    return list1;
}
```

15. 56.4

- 17. A) The printList function should have a return type of void. Also, the use of the head pointer to walk down the list destroys the list: use an auxiliary pointer initialized to head instead. B) Eventually the pointer p becomes NULL, at which time the attempt to access p->next will result in an error. Replace the test p->next in the while loop with p. Also, the function fails to declare a return type of void. C) The function should declare a return type of void. Also, the function uses p++ erroneously in place of p = p->next when attempting to move to the next node in the list. D) Replace nodeptr->next = NULL; with delete nodeptr;

## Chapter 18

- 1. Last In First Out

- 3. A static stack has all its storage allocated at once, when the stack is created. A dynamic stack allocates storage for each element as it is added. Normally, static stacks use array-based implementations, whereas dynamic stacks use linked lists.

- 5. It takes an existing container and implements a new interface on top of it to adapt it to a different use.

- 7. First In First Out

- 9. the front of the queue

- 11. lists and deques

![](img/9245f44394d422ccff065269d9e9978e_1230_0.png)

- 15. Assuming a circular array buffer:

| 10 | | 9 | 12 |
|---|---|---|---|
| rear | | front | |

- 17. Use two stacks, a main stack and an auxiliary stack. The main stack will store all items that are currently enqueued.

  - To enqueue a new item, push it onto the main stack.
  - To dequeue an item, keep popping items from the main stack and pushing them onto the auxiliary stack until the main stack is empty, then pop and store the top element from the auxiliary stack into some variable X. Now keep popping items from the auxiliary stack and pushing them back onto the main stack till the auxiliary stack is empty. Return the stored item X.
  - To check if the queue is empty, see if the main stack is empty.

## Chapter 19

- 1. root node

- 3. leaf node

- 5. inorder, preorder, and postorder

```cpp
7. struct TreeNode
{
    int value;
    TreeNode *left, *middle, *right;
};
```

- 9. To traverse a ternary tree in preorder, visit the root, then traverse the left, middle,
  and right subtrees.

  preorder(ternarytree)
  If (ternarytree != NULL)
      visit the root
      preorder left subtree of ternarytree
      preorder middle subtree of ternarytree
      preorder right subtree of ternarytree
  End If
  End preorder

- 11. We must decide whether to visit the root right after the traversal of the left subtree
  or right after the traversal of the middle subtree.

```
13. int largest(TreeNode *tree)
Set a pointer p to the root node of tree
While node at p has a right child Do
    Set p to the right child of the node at p
End While
return value in the node at p
End largest
```

```
15. int smallest(TreeNode *tree)
Set a pointer p to the root node of tree
While node at p has a left child Do
    Set p to the left child of the node at p
End While
return value in the node at p
End smallest
```

- 17. 3 7 9 10 12 14 18 20 22 24 30

- 19. 3 10 9 7 14 20 18 30 24 22 12

This page intentionally left blank

## Symbols and Numerics

- # (preprocessor directive symbol), 11, 28, 30. *See also* preprocessor directives
- += (combined assignment operator), 105
- %= (modulus assignment operator), 62-63, 86
- && (logical AND operator), 187-189
- & (address operator), 638, 646
- & (reference variable), 369
- *= (combined assignment operator), 105
- * (indirection operator), 15, 639
- * (multiplication operator), 62, 86
- * (pointer variable), 639
- ** (exponentiation operator), 252-257
- ** (combined assignment operator), 105
- + (addition operator), 62, 86
- + (concatenation operator), 124
- { } (braces), 30, 87
- :: (scope resolution operator), 417
- ; (semicolon), 15, 30
- << (stream insertion operator), 220-222
- << (less than or equal to operator), 156-157
- < (less than operator), 156-157
- <> (angle brackets), 30, 449
- == (equal to operator), 156-157, 166
- = (assignment operator), 15, 39, 60, 156, 166, 247
- () (parentheses), 29, 30
- -- (decrement operator), 252-257
- / (forward slash), 35
- / (division operator), 62, 63, 86
- // (single line comment), 28, 30, 66
- /= (combined assignment operator), 105
- /* */ (multi-line comment), 66
- \ (backslash), 34-35
- \ (backslash escape sequence), 35

- \' (single quote escape sequence), 35
- \" (double quote escape sequence), 35
- ~ (negation operator), 61, 86, 86
- - (subtraction operator), 62, 86
- -- (decrement operator), 670-677
- *= (combined assignment operator), 105
- " (character literal symbol), 52, 54
- " (string literal symbol), 30, 39, 40, 54
- >> (greater than operator), 156-157
- >= (greater than or equal to operator), 156-157
- >> (stream extraction operator), 220-222
- > (string literal symbol), 78-80, 120, 122-123, 293
- ! (NOT operator), 187, 191-193
- != (not equal to operator), 156-157
- ?: (conditional operator), 207-210
- ~ (destructor), 429
- | (logical OR operator), 187, 189-191
- 1D array. *See* one-dimensional array
- 2D array. *See* two-dimensional array

### A

- \a (alarm escape sequence), 35
- abs function, 131
- abstract base class, 944-947
- abstract data type (ADT), 407-408
- abstract function, 944
- abstraction, 407-408
- access specifiers, 416
- base classes, 765-768
- member, 767
- private, 768
- protected, 768
- public, 768
- access specifiers, 413
- accumulator, 272-273
- summing values with, 523

- Ackermann's function, 910
- actual arguments, 335
- actual parameters, 335
- addition operator (+), 62, 86
- address operator (&), 638, 646
- array, 537-538, 655
- defined, 5
- pointer, 646, 650-651
- print format, 638
- variable, 638
- address operator (&), 638, 646
- ADT. *See* abstract data type (ADT)
- Advanced Software Enterprise case study, 827-828
- aggregation
- defined, 752
- has-a relation, 752, 757
- through pointers, 754-755
- algorithms
- analysis of, 619-627
- asymptotic complexity, 625-627
- average-case complexity, 625
- complexity, 621-622
- computational problems, 620-621
- defined, 8
- efficiency of, 619
- recursion, 627
- search, 595-601
- sorting, 605-613
- worst-case complexity, 623-625
- ALU (arithmetic and logic unit), 4
- American Standard Code for Information Interchange. *See* ASCII
- ampersand (&)
- address operator, 638, 646
- reference variable, 369

