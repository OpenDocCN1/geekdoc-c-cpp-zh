
## Queue
map_ [ ]
size_ 6
start_
cur_ [ ]
first_ [ ]
last_ [ ]
block_ [ ]
finish_
cur_ [ ]
first_ [ ]
last_ [ ]
block_ [ ]

## Map
0
0
...
0

## Block
x0
x1

## Block
x2
x3
x4
x5

## Block
x6
x7

- advantages:
  - elements never change their location so pointers and references to elements are stable
- disadvantages:
  - although each individual block holding element data is contiguous, blocks not contiguous
  - although elements are never relocated by insertions and removals, iterators can be invalidated
- similar data structure used in some implementations of `std::deque`

- doubly-linked list implementation of queue
- code example:

```
// queue node
template <class T> struct Node {
    Node* next_; // pointer to next entry in queue
    Node* prev_; // pointer to previous entry in queue
    T elem_; // element data
};

template <class T> class Queue {
    // ...
    Node<T>* first_; // first entry in queue
    Node<T>* last_; // last entry in queue
    std::size_t size_; // number of queued elements
};
```

- enqueue operation uses insert operation of linked list to insert element at end of list
- dequeue operation uses remove operation of linked list to remove element at head of list
- front operation provides access to element at head of list

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1522_0.png)

## Remarks on Node-Based Implementation of Queue

- advantages:
  - enqueue and dequeue operations can be performed in O(1) time
  - stable element references
- disadvantages:
  - elements not stored contiguously in memory

## Section 6.3.2

## Multiway and Binary Trees

## Trees

- tree is non-linear hierarchical data type
- tree consists of zero or more nodes
- except root, each node has parent
- each node has zero or more children
- tree containing no nodes is empty
- node q said to be parent of node n if n is child of q
- root node: node in tree with no parent
- node q said to be sibling of node n if q and n have same parent
- tree said to be ordered if linear ordering of children of each node

### example:

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1525_0.png)

- A is root node
- B is child of A
- A is parent of B
- C and D are siblings of B

- path of length k in tree is sequence of k + 1 nodes n0,n1,...,nk where ni is parent of ni+1
- node q said to be ancestor of node n if q is on path from root node to n
- node q is said to be descendant of node n if q on path from n to leaf
- every node is both ancestor and descendant of itself
- node q said to be proper ancestor of n if ancestor of, and distinct from, n
- node q is said to be proper descendant of n if q is descendant of, and distinct from, n

### example:

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1526_0.png)

- A, B, F is path of length 2
- A and B are proper ancestors of E
- E and F are proper descendants of B
- B is ancestor and descendant of B

## Tree Terminology (Continued 1)

- subtree rooted at node n is tree that consists of n and all of its descendants (e.g., subtree of root is entire tree)
- degree of node is number of its children
- degree of tree is maximum node degree taken over all nodes in tree
- internal node is node that has at least one child
- external node (also called leaf node) is node that does not have any children

### example:

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1527_0.png)

- tree consisting of nodes B, E, and F is subtree associated with node B
- degree of node B is 2
- degree of tree is 3
- A, B, and D are internal nodes
- C, E, F, G, and H are leaf nodes

## Tree Terminology (Continued 2)

- depth of node (also called level) is length of path from root to node (or equivalently, number of proper ancestors of node) (e.g., root node has depth of zero)

- dth level of tree is all nodes at depth d in tree

- height of node is length of longest path from node to any leaf (e.g., leaf node has height of zero)

- height of tree is maximum node height taken over all nodes in tree (i.e., height of root) if tree is nonempty; otherwise, defined to be – 1

### example:

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1528_0.png)

- depths of nodes C and E are 1 and 2, respectively
- nodes B, C, and D are at level 1
- height of node D is 1
- height of tree is 2

- weight of node n is number of descendant leaf nodes possessed by n

- weight of tree is number of leaf nodes in tree (i.e., weight of root node)

### example:

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1529_0.png)

- weights of nodes B and C are 2 and 0, respectively

- weight of tree is 5

## Tree Traversal

- preorder traversal: node visited before its descendants (i.e., parent before children)
- postorder traversal: node visited after its descendants (i.e., children before parent)
- preorder traversal might be used, for example, to print hierarchical document, where nodes correspond to sections in document
- postorder traversal might be used, for example, to compute space used by files in directory and its subdirectories

### example:

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1530_0.png)

- preorder traversal visits nodes in order: A, B, E, F, C, D, G, H
- postorder traversal visits nodes in order: E, F, B, C, G, H, D, A

## Applications of Trees

- representing directory tree in hierarchical file system
  - each internal node corresponds to directory
  - each leaf node corresponds to file (or empty directory)

- representing arithmetic expressions
  - each internal node corresponds to operator
  - each leaf node corresponds to operand

- representing decision-making process
  - each internal node corresponds to question with yes/no answer
  - each leaf node corresponds to final outcome of decision-making process

- searching for elements in collection
  - nodes correspond to elements in collection
  - nodes positioned in tree based on element keys

- tree ADT provides abstraction of tree data type

- operations provided by tree ADT include:

- clear: remove all nodes from tree

- size: get number of nodes in tree

- is empty: test if tree is empty (i.e., contains no nodes)

- root: get root node of tree

- parent: get parent of node (which is not root)

- children: get children of node

- is internal: test if node is internal node

- is external: test if node is external node

- is root: test if node is root

- replace: replace element in node

- may provide iterator ADT for traversing tree

- often tree ADT by itself is not particularly useful

- instead, tree ADT typically used to build other more task-specific ADTs (e.g., set ADT, multiset ADT, and so on)

- node-based implementation of tree
- each node has pointer to first child and next sibling
- subsequent children can be accessed by following sibling pointers from first child
- allows size of node data structure to be constant (i.e., independent of maximum number of children)
- code example:

```
template <class T> struct Node {
    Node* parent_; // pointer to parent
    Node* child_; // pointer to first child
    Node *sibling_; // pointer to next sibling
    T elem_;
};

template <class T> class Tree {
    // ...
    Node<T>* root_; // pointer to root node
    std::size_t size_; // number of nodes in tree
};
```

**Tree**
root_ [ ]
size_ 6

**Node**
parent_ 0
child_
sibling_ 0
elem_

**Node**
parent_ [ ]
child_ 0
sibling_ [ ]
elem_ [ ]

**Node**
parent_ [ ]
child_
sibling_ [ ]
elem_ [ ]

**Node**
parent_ [ ]
child_ 0
sibling_ 0
elem_ [ ]

**Node**
parent_ [ ]
child_ 0
sibling_ [ ]
elem_ [ ]

**Node**
parent_ [ ]
child_ 0
sibling_ 0
elem_ [ ]
