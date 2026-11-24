
## Circular Linked Lists

```c
void printList(struct Node* head) {
    while (head != NULL) {
        printf("%d <-- ", head->data);
        head = head->next;
    }
    printf("NULL\n");
}

int main() {
    struct Node* head = NULL;
    struct Node* second = NULL;
    struct Node* third = NULL;

    head = (struct Node*)malloc(sizeof(struct Node));
    second = (struct Node*)malloc(sizeof(struct Node));
    third = (struct Node*)malloc(sizeof(struct Node));

    head->data = 1;
    head->next = second;
    head->prev = NULL;

    second->data = 2;
    second->next = third;
    second->prev = head;

    third->data = 3;
    third->next = NULL;
    third->prev = second;

    printList(head);

    return 0;
}
```

Circular linked lists are similar to singly or doubly linked lists, but the last node points back to the first node, creating a circular structure. This allows continuous traversal. Below is an example of a circular singly linked list:

```c
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node* next;
};

void printList(struct Node* head) {
    struct Node* current = head;

    if (head != NULL) {
        do {
            printf("%d -> ", current->data);
            current = current->next;
        } while (current != head);
        printf("\n(head)\n");
    }
}

int main() {
    struct Node* head = NULL;
    struct Node* second = NULL;
    struct Node* third = NULL;

    head = (struct Node*)malloc(sizeof(struct Node));
    second = (struct Node*)malloc(sizeof(struct Node));
    third = (struct Node*)malloc(sizeof(struct Node));

    head->data = 1;
    head->next = second;

    second->data = 2;
    second->next = third;

    third->data = 3;
    third->next = head;

    printList(head);

    return 0;
}
```

Linked lists in C provide flexibility and efficiency in managing data. Singly, doubly, and circular linked lists offer various advantages depending on the specific requirements of a program or algorithm. Understanding and mastering linked lists is essential for any C programmer, as they form the foundation for more complex data structures and algorithms.

## Stacks and Queues

Stacks and queues are fundamental data structures in computer science, widely used in C programming to solve various problems efficiently. In this discussion, we'll delve into the concepts of stacks and queues, explore their implementation in C, and showcase their applications through examples.

### Stacks in C

A stack is a Last In, First Out (LIFO) data structure, resembling a collection of items arranged in a pile. The last item added is the first one to be removed. In C, stacks are commonly implemented using arrays or linked lists.

### Implementation using Arrays

Let's consider a simple implementation of a stack using an array in C:

```c
#define MAX_SIZE 100
typedef struct {
    int items[MAX_SIZE];
    int top;
} Stack;

void initialize(Stack* stack) {
    stack->top = -1;
}

void push(Stack* stack, int value) {
    if (stack->top < MAX_SIZE - 1) {
        stack->items[++stack->top] = value;
    } else {
        printf("Stack Overflow: Cannot push more elements.\n");
    }
}

int pop(Stack* stack) {
    if (stack->top >= 0) {
        return stack->items[stack->top--];
    } else {
        printf("Stack Underflow: Cannot pop from an empty stack.\n");
        return -1; // Signifying an error condition
    }
}
```

### Applications of Stacks

- Function Call Management: Stacks are used to manage function calls and returns. When a function is called, its return address is pushed onto the stack, and when the function completes, the address is popped, allowing the program to return to the caller.

- Expression Evaluation: Stacks are employed to evaluate arithmetic expressions, ensuring proper precedence and order of operations. Operand values and operators are pushed and popped as needed.

### Queues in C

A queue is a First In, First Out (FIFO) data structure, akin to a line of people waiting. The first person who joins the queue is the first one to be served. In C, queues can be implemented using arrays or linked lists.

### Implementation using Arrays

Here's a basic implementation of a queue using an array in C:

```c
#define MAX_SIZE 100
typedef struct {
    int items[MAX_SIZE];
    int front, rear;
} Queue;

void initialize(Queue* queue) {
    queue->front = -1;
    queue->rear = -1;
}

void enqueue(Queue* queue, int value) {
    if (queue->rear < MAX_SIZE - 1) {
        queue->items[++queue->rear] = value;
        if (queue->front == -1) { // Adjust front for the first
            queue->front = 0;
        }
    } else {
        printf("Queue Overflow: Cannot enqueue more elements.\n");
    }
}

int dequeue(Queue* queue) {
    if (queue->front <= queue->rear) {
        return queue->items[queue->front++];
    } else {
        printf("Queue Underflow: Cannot dequeue from an empty queue.\n");
        return -1; // Signifying an error condition
    }
}
```

### Applications of Queues

- Task Scheduling: Queues are essential in managing tasks that need to be processed in a specific order, ensuring fairness in task execution.

- Breadth-First Search (BFS): Queues are employed in graph algorithms like BFS, where nodes are explored level by level.

### Examples Illustrating Stacks and Queues

Let's consider a practical example of using stacks and queues to check for palindrome strings in C.

### Palindrome Check using Stacks

```c
#include <stdio.h>
#include <stdbool.h>
#include <string.h>

bool isPalindrome(char str[]) {
    Stack stack;
    initialize(&stack);

    int len = strlen(str);

    for (int i = 0; i < len / 2; ++i) {
        push(&stack, str[i]);
    }

    for (int i = (len + 1) / 2; i < len; ++i) {
        if (pop(&stack) != str[i]) {
            return false;
        }
    }

    return true;
}
```

### Queue-Based BFS

Consider a simple BFS implementation using a queue to traverse a graph:

```c
#include <stdio.h>
#include <stdbool.h>

#define MAX_VERTICES 100

// Assume graph is represented as an adjacency matrix
int graph[MAX_VERTICES][MAX_VERTICES];
bool visited[MAX_VERTICES];

void bfs(int start, int vertices) {
    Queue queue;
    initialize(&queue);

    enqueue(&queue, start);
    visited[start] = true;

    while (queue.front <= queue.rear) {
        int current = dequeue(&queue);
        printf("%d ", current);

        for (int i = 0; i < vertices; ++i) {
            if (graph[current][i] && !visited[i]) {
                enqueue(&queue, i);
                visited[i] = true;
            }
        }
    }
}
```

Stacks and queues are versatile data structures in C, finding applications in various domains. Their efficient implementation is crucial for solving problems in areas such as algorithm design, data processing, and system development. Understanding these fundamental structures is essential for any programmer aspiring to master C programming.

## Trees in C

Binary trees are fundamental data structures in computer science and play a crucial role in various algorithms and applications. A binary tree is a hierarchical data structure composed of nodes, where each node has at most two children, referred to as the left and right child. The topmost node is called the root, and nodes with no children are called leaves.

### Properties of Binary Trees

- Root: The topmost node of the tree.
- Node: Each element in the tree containing data and references to its left and right children.
- Leaf: A node with no children.
- Height: The length of the longest path from the root to a leaf.
- Depth: The level of a node in the tree, with the root at level 0.
- Parent and Child: A node is a parent to its children, and conversely, children have a parent.
- Subtree: A tree formed by a node and its descendants.

### Basic Binary Tree Implementation in C

Let's start with a simple representation of a binary tree in C using structures:

```c
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node* left;
    struct Node* right;
};

struct Node* createNode(int data) {
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = data;
    newNode->left = newNode->right = NULL;
    return newNode;
}

int main() {
    // Creating a sample binary tree
    struct Node* root = createNode(1);
    root->left = createNode(2);
    root->right = createNode(3);
    root->left->left = createNode(4);
    root->left->right = createNode(5);

    // Further operations and traversals can be applied here

    return 0;
}
```

### Traversal Algorithms

Traversal is the process of visiting all nodes in a tree in a specific order. There are three common ways to traverse a binary tree:

### Inorder Traversal
