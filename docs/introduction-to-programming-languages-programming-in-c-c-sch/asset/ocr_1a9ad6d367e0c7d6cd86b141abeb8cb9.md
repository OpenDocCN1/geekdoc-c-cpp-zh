As data are searched much often than data are inserted, it is critical to make search faster than insertion. The complexity of search algorithms on different data structures is listed as follows:

+   - The complexity is O(n) for linear search of data stored in arrays or linked lists.
+   - The complexity is O(n) for binary search is O(logn), if the binary tree is balanced.
+   - The complexity is O(n) for binary search is O(logn), if the binary tree is binary.

The following code shows a simple implementation of search and insertion of binary search tree, where the common functions main and branching are similar to those discussed in the linked list section.

```
#include <stdio.h>
#include <string.h>
#include <stdlib.h> // used by malloc
#include <time.h>
struct treeNode {
 int data;
 struct treeNode *left, *right; // pointers to left and right
} *root = 0; //root is a global pointer to the root entry
void branching(char); // function forward declaration
void insertion();
struct treeNode* search(struct treeNode *, int);
void traverse(struct treeNode *);
main() { // print a menu for selection
 char ch = 'i';
 srand( (unsigned)time( 0 ) ); // Use current time as seed
 while ( ch != 'q') {
 printf("Enter your selection\n");
 printf(" i: insert a new entry\n");
 printf(" s: search an entry\n");
 printf(" t: traverse the tree and print\n");
 printf(" q: quit \n");
 fflush(stdin); // flush the input buffer
 ch = tolower(getchar());
 branching(ch);
 }
}
void branching(char c) { // branch to different tasks
 int key;
 switch(c) {
 case 'i':
 insertion(); // Not passing root, but use it as global
 break;
 case 's':
 printf("Enter the key to search\n");
 scanf("%d", &key);
 search(root, key); // root call-by-value
```