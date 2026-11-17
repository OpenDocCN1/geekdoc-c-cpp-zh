
![](img/a735f9b626e35f219906b2e4385b73b7_628_0.png)

## Figure 15 (continued) Removing the Maximum Value from a Heap

Inserting and removing heap elements is very efficient. The reason lies in the balanced shape of a heap. The insertion and removal operations visit at most b nodes, where b is the height of the tree. A heap of height h contains at least 2^(h-1) elements, but less than 2^h elements. In other words, if n is the number of elements, then

```
2^{h-1} \le n < 2^h
```

or

```
h - 1 \le \log_2(n) < h
```

> Inserting or removing a heap element is an O(log n) operation.

This argument shows that the insertion and removal operations in a heap with n elements take O(log(n)) steps.

![](img/a735f9b626e35f219906b2e4385b73b7_629_0.png)

## Figure 16 Storing a Heap in an Array

> The regular layout of a heap makes it possible to store heap nodes efficiently in an array.

Contrast this finding with the situation of binary search trees. When a binary search tree is unbalanced, it can degenerate into a linked list, so that in the worst case insertion and removal are O(n) operations.

Heaps have another major advantage. Because of the regular layout of the heap nodes, it is easy to store the node values in an array. First store the first layer, then the second, and so on (see Figure 16). For convenience, we leave the 0 element of the array empty. Then the child node of the node with index i have index 2 · i and 2 · i + 1, and the parent node of the node with index i has index i / 2. For example, as you can see in Figure 16, the children of node 4 are nodes 8 and 9, and the parent is node 2.

Storing the heap values in an array may not be intuitive, but it is very efficient. There is no need to allocate individual nodes or to store the links to the child nodes. Instead, child and parent positions can be determined by very simple computations.

The program at the end of this section contains an implementation of a heap of integers. Using templates, it is easy to extend the class to a heap of any ordered type. (See Horstmann and Budd, Big C++, 2nd ed., Chapter 16, for more information about templates.)

## ch14/heap.cpp

```cpp
#include <iostream>
#include <vector>

using namespace std;

//**
// This class implements a heap.

class Heap
{
public:
/**
 * Constructs an empty heap.
 */
Heap();
/**
 * Adds a new element to this heap.
 * @param new_element the element to add
 */
void push(int new_element);
/**
 * Gets the maximum element stored in this heap.
 * @return the maximum element
 */
int top() const;
/**
 * Removes the maximum element from this heap.
 */
void pop();
/**
 * Returns the number of elements in this heap.
 */
int size() const;
private:
/**
 * Turns the tree back into a heap, provided only the root
 * violates the heap condition.
 */
void fix_heap();
/**
 * Returns the index of the left child.
 * @param index the index of a node in this heap
 * @return the index of the left child of the given node
 */
int get_left_child_index(int index);
/**
 * Returns the index of the right child.
 * @param index the index of a node in this heap
 * @return the index of the right child of the given node
 */
int get_right_child_index(int index);
/**
 * Returns the index of the parent.
 * @param index the index of a node in this heap
 * @return the index of the parent of the given node
 */
int get_parent_index(int index);
/**
 * Returns the value of the left child.
 * @param index the index of a node in this heap
 * @return the value of the left child of the given node
 */
int get_left_child(int index);
/**
Returns the value of the right child.
@param index the index of a node in this heap
@return the value of the right child of the given node
*/
int get_right_child(int index);
/**
Returns the value of the parent.
@param index the index of a node in this heap
@return the value of the parent of the given node
*/
int get_parent(int index);
vector<int> elements;
};
Heap::Heap()
{
   elements.push_back(0);
}
void Heap::push(int new_element)
{
   // Add a new element
   elements.push_back(0);
   int index = elements.size() - 1;
   // Demote parents that are smaller than the new element
   while (index > 1
      && get_parent(index) < new_element)
   {
      elements[index] = get_parent(index);
      index = get_parent_index(index);
   }
   // Store the new element into the vacant slot
   elements[index] = new_element;
}
int Heap::top() const
{
   return elements[1];
}
void Heap::pop()
{
   // Remove last element
   int last_index = elements.size() - 1;
   int last = elements[last_index];
   elements.pop_back();
   if (last_index > 1)
   {
      elements[1] = last;
      fix_heap();
   }
}
131 int Heap::size() const
132 {
133     return elements.size() - 1;
134 }
135 
136 void Heap::fix_heap()
137 {
138     int root = elements[1];
139 
140     int last_index = elements.size() - 1;
141     // Promote children of removed root while they are larger than last
142     int index = 1;
143     bool more = true;
144     while (more)
145     {
146         int child_index = get_left_child_index(index);
147         if (child_index <= last_index)
148         {
149             // Get larger child
150             int child = get_left_child(index);
151             // Get right child first
152             int child = get_left_child(index);
153             // Use right child instead if it is larger
154             if (get_right_child_index(index) <= last_index
155                 && get_right_child(index) > child)
156             {
157                 child_index = get_right_child_index(index);
158                 child = get_right_child(index);
159             }
160         }
161 
162         // Check if smaller child is larger than root
163         if (child > root)
164         {
165             // Promote child
166             elements[index] = child;
167             index = child_index;
168         }
169         else
170         {
171             // Root is larger than both children
172             more = false;
173         }
174     }
175     else
176     {
177         // No children
178         more = false;
179     }
180 }
181 
182 // Store root element in vacant slot
183 elements[index] = root;
184 }
185 
186 int Heap::get_left_child_index(int index)
187 {
188     return 2 * index;
189 }
}
int Heap::get_right_child_index(int index)
{
   return 2 * index + 1;
}
int Heap::get_parent_index(int index)
{
   return index / 2;
}
int Heap::get_left_child(int index)
{
   return elements[2 * index];
}
int Heap::get_right_child(int index)
{
   return elements[2 * index + 1];
}
int Heap::get_parent(int index)
{
   return elements[index / 2];
}
int main()
{
   Heap tasks;
   tasks.push(2);
   tasks.push(3);
   tasks.push(2);
   tasks.push(1);
   tasks.push(4);
   tasks.push(9);
   tasks.push(1);
   tasks.push(5);
   while (tasks.size() > 0)
   {
      int task = tasks.top();
      tasks.pop();
      cout << task << endl;
   }
   return 0;
}
```

Program Run

```
9
5
4
3
2
2
1
1
```

19. Could we store a binary search tree in an array so that we can quickly locate the children by looking at array locations 2 * index and 2 * index + 1?

20. Consider the following sorting algorithm. Let a be an array with n elements. In the first phase, insert a[0], a[1], and so on, into a heap that is stored in the same array. (After k insertions, the heap occupies the first k elements of the array, and the elements that have yet to be inserted occupy the remaining n - k elements.) In the second phase, keep removing the largest element from the heap and store it in the vacant position at the end of the heap, that is, at a[n - 1], a[n - 2], and so on. What is the efficiency of this algorithm?

21. What advantage does the algorithm described in Self Check 20 have over the merge sort algorithm?

22. Consider the heap

```
  9   10
 7   6   5   8
3 2   1       4
```

What is the heap when the value 11 is inserted?

23. Consider the heap

```
  9   10
 7   6   5   8
3 2   1       4
```

What is the heap when the maximum is removed?

24. Which binary trees correspond to the arrays 1 2 3 4 5 6 7 8 9 10 and 10 9 8 7 6 5 4 3 2 1? Which of them is a max-heap?

Practice It Now you can try these exercises at the end of the chapter: P14.17, P14.18.

## CHAPTER SUMMARY

### Describe the set data type and its implementation in the C++ library.

- A set is an unordered collection of distinct elements.
- Sets don't have duplicates. Adding a duplicate of an element that is already present is ignored.
- The standard C++ set class stores values in sorted order.
- A multiset (or bag) is similar to a set, but elements can occur multiple times.

### Explain the implementation of a binary search tree and its performance characteristics.

- A binary tree consists of nodes, each of which has at most two child nodes.
- All nodes in a binary search tree fulfill the property that the descendants to the left have smaller data values than the node data value, and the descendants to the right have larger data values.
- To insert a value in a binary search tree, recursively insert it into the left or right subtree.
