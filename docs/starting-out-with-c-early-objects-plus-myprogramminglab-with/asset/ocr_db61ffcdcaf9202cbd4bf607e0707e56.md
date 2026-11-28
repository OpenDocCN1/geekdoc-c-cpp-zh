+   12. Write a function
+   
+   ListNode *removeFirst(ListNode *ptr)
+   
+   that is passed a linked list as parameter, and returns the tail of the list: that is, it removes the first node and returns what is left. The function should deallocate the storage of the removed node. The function returns NULL if the list passed to it is empty.

+   13. Write a function
+   
+   ListNode *ListConcat(ListNode *list1, ListNode *list2)
+   
+   That concatenates the items in list2 to the end of list1 and returns the resulting list.

# Predict the Output

For each of the following program fragments, predict what the output will be.

+   14. ListNode *p = new ListNode(56.4);
+   p = new ListNode(34.2, p);
+   cout << (*p).value << endl << p->value;

+   15. ListNode *p = new ListNode(56.4);
+   p = new ListNode(34.2, p);
+   ListNode *q = p->next;
+   cout << q->value;

+   16. ListNode *p = new ListNode(56.4, new ListNode(31.5));
+   ListNode *q = p;
+   while (q->next->next != NULL)
+   q = q->next;
+   cout << q->value;

# Find the Errors

+   17. Each of the following member functions for performing an operation on a linked list of type NumberList has at least one error. Explain what is wrong and how to fix it.

+   A) NumberList::printList( )
+   {
+   while(head)
+   {
+   cout << head->value;
+   head = head->next;
+   }
+   }

+   B) NumberList::printList( )
+   {
+   ListNode *p = head;
+   while (p->next)
+   {
+   cout << p->value;
+   p = p->next;
+   }
+   }