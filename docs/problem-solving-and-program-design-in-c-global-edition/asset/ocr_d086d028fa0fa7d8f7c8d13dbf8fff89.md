# Problem Constant

SENT -999 /* sentinel value */

# Problem Input

int next_key /* each record key */

# Problem Output

ordered_list_t my_list /* the ordered list */

# DESIGN

# ALGORITHM

+   1. Create an empty ordered list.
+   2. for each nonsentinel input key
+   3. Insert the key in the ordered list.
+   4. Display the ordered list and its size.
+   5. for each nonsentinel input key
+   6. Delete node marked by key.
+   7. if deletion is successful
+      8. Display the ordered list and its size.
+      else
+      9. Display error message.

# IMPLEMENTATION

The type definitions and main function are shown in Fig. 13.32. Algorithm step 1 is accomplished through initialization of an ordered list variable at declaration. Steps 2 and 5 use typical sentinel-controlled for loops. Steps 6 and 7 are combined since we can design function delete to return as the function value a flag indicating the success or failure of its attempt to delete a node.

# FUNCTIONS INSERT, DELETE, AND PRINT LIST

Function insert is similar to our add_to_queue function in that both the size and pointer components of our ordered list structure will require modification. However, function insert differs from our queue functions in that we must first search our linked list of nodes for the proper place to insert. Finding the right place to insert is quite simple to conceptualize if we use a recursive approach. We use recursion in our design of helper function insert_in_order, the function that handles the linked list aspect of element insertion. Then function insert can simply increment the list size and update the value of the list head pointer with the value resulting from a call to insert_in_order.