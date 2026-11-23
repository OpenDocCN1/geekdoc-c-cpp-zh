
## Binary Search Trees (BST)

![](img/d30fe075b79bcfb1f5ef7440f98517d8_108_0.png)

A binary search tree (BST) is a binary tree on which nodes are ordered in the following way:

- The key in the left subtree is less than the key in its parent node.
- The key in the right subtree is greater than or equal to the key in its parent node.

## Binary Search Tree ADT Operations

- **Insert(k):** Insert an element k into the tree.
- **Delete(k):** Delete an element k from the tree.
- **Search(k):** Search a particular value k into the tree if it is present or not.
- **FindMax():** Find the maximum value stored in the tree.
- **FindMin():** Find the minimum value stored in the tree.

The average Time Complexity of all the above operations on a binary search tree is O(log n) in the case when the tree is balanced.

The worst-case Time Complexity will be O(n) when the tree is skewed. A binary tree is skewed when the tree is not balanced.

- Right Skewed binary tree: A binary tree in which each node is having either only a right child or no child at all.
- Left Skewed binary tree: A binary tree in which each node is having either only a left child or no child at all.

## Balanced Binary Search Tree

There are few binary search trees, which always keep themselves balanced. Most important among them are Red-Black Tree (RB-Tree) and AVL tree.

The standard template library (STL) is implemented using this Red-Black Tree (RB-Tree).

## Priority Queue (Heap)

![](img/d30fe075b79bcfb1f5ef7440f98517d8_110_0.png)

| 8 | 5 | 7 | 4 | 1 | 6 | 3 | 2 |
|---|---|---|---|---|---|---|---|

## Max Heap

![](img/d30fe075b79bcfb1f5ef7440f98517d8_110_1.png)

Priority queue is implemented using a binary heap data structure. In a heap, the records are stored in an array so that each key is larger than its two children keys. Each node in the heap follows the same rule that the parent value is greater than its children.

- There are two types of the heap data structure:
  - Max heap: each node should be greater than or equal to each of its children.
  - Min heap: each node should be smaller than or equal to each of its children.

A heap is a useful data structure when you want to get max/min one by one from data. Heap-Sort uses max heap to sort data in increasing/decreasing order.

## Heap ADT Operations

- **Insert()** - Adding a new element to the heap. The Time Complexity of this operation is **O(log(n))**
- **Extract()** - Extracting max for max heap case (or min for min heap case). The Time Complexity of this operation is **O(log(n))**
- **Heapify()** - To convert a list of numbers in an array into a heap. This operation has a Time Complexity **O(n)**
- **Delete()** - Delete an element from the heap. The Time Complexity of this operation is **O(log(n))**

## Hash-Table

![](img/d30fe075b79bcfb1f5ef7440f98517d8_112_0.png)

A Hash-Table is a data structure that maps keys to values. Each position of the Hash-Table is called a slot. The Hash-Table uses a hash function to calculate an index of an array of slots. We use the Hash-Table when the number of keys actually stored is small relative to the number of possible keys.

- Create an array of size M to store objects, this array is called Hash-Table.
- Find a hash code of an object by passing it through the hash function.
- Take module of hash code by the size of Hash-Table to get the index of the table where objects will be stored.
- Finally store these objects in the designated index.

- Find a hash code of the object we are searching for by passing it through the hash function.
- Take module of hash code by the size of Hash-Table to get the index of the table where objects are stored.
- Finally, retrieve the object from the designated index.

## Hash-Table Abstract Data Type (ADT)

ADT of Hash-Table contains the following functions:

- **Insert(x):** Add object x to the data set.
- **Delete(x):** Delete object x from the data set.
- **Search(x):** Search object x in data set.

The Hash-Table is a useful data structure for implementing a dictionary. The average time to search for an element in a Hash-Table is O(1). A Hash Table generalizes the notion of an array.

## Dictionary / Symbol Table

A symbol table is a mapping between a string (key) and a value, which can be of any data type. A value can be an integer such as occurrence count, dictionary meaning of a word and so on.

## Binary Search Tree (BST) for Strings

Binary Search Tree (BST) is the simplest way to implement symbol table. Simple string compare function can be used to compare two strings. If all the keys are random, and the tree is balanced, then on an average key lookup can be done in logarithmic time.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_114_0.png)

BINARY SEARCH TREE AS DICTIONARY

## Hash-Table

The Hash-Table is another data structure, which can be used for symbol table implementation. Below Hash-Table diagram, we can see the name of that person is taken as the key, and their meaning is the value of the search. The first key is converted into a hash code by passing it to appropriate hash function. Inside hash function the size of Hash-Table is also passed, which is used to find the actual index where values will be stored. Finally, the value that is the meaning of name is stored in the Hash-Table, or you can store a reference to the string which stores meaning can be stored into the Hash-Table.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_115_0.png)

Hash-Table has an excellent lookup of constant time.

Let us suppose we want to implement autocomplete box feature of Google search. When you type some string to search in google search, it proposes some complete string even before you have finished typing. BST cannot solve this problem as related strings can be in both right and left subtree.

The Hash-Table is also not suited for this job. One cannot perform a partial match or range query on a Hash-Table. Hash function transforms a string to a number. Moreover, a good hash function will give a distributed hash code even for a partial string and there is no way to relate two strings in a Hash-Table.

Trie and Ternary Search tree are a special kind of tree, which solves partial match, and range query problem well.

## Trie

Trie is a tree, in which we store only one character at each node. This final key value pair is stored in the leaves. Each node has K children, one for each possible character. For simplicity purpose, let us consider that the character set is 26, corresponding to different characters of English alphabets.

Trie is an efficient data structure. Using Trie, we can search the key in O(M) time, where M is the maximum string length. Trie is also suitable for solving partial match and range query problems.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_116_0.png)

## Ternary Search Trie / Ternary Search Tree

Tries have a very good search performance of O(M) where M is the maximum size of the search string. However, tries have very high space requirement. Every node in a Trie contains references to multiple nodes, each reference corresponds to possible characters of the key. To avoid this high space requirement, Ternary Search Trie (TST) is used.

A TST avoids the heavy space requirement of the traditional Trie while still keeping many of its advantages. In a TST, each node contains a character, an end of key indicator, and three pointers. The three pointers are corresponding to current character held by the node (equal), characters less than and characters greater than.

The Time Complexity of ternary search tree operation is proportional to the height of the ternary search tree. In the worst case, we need to traverse up to 3 times that many links. However, this case is rare.

Therefore, TST is a very good solution for implementing Symbol Table, Partial match and range query.

![](img/d30fe075b79bcfb1f5ef7440f98517d8_117_0.png)

Ternary Search Tree
