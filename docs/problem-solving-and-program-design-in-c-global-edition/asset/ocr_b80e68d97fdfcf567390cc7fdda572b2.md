# Algorithm for insert_in_order

+   1. if the list is empty /* simple case 1 */
+      2. The new list is just a new node containing the new key and an empty restp component.
+      else if the key to insert should precede /* simple case 2 */
+      the list's first node
+      3. The new list is a new node containing the new key and with the old list as the restp component.
+      else /* recursive step */
+      4. The new list starts with the first value of the old list. The restp component is the rest of the old list with the new node correctly inserted.

Figure 13.33 illustrates the three possibilities, and Fig. 13.34 shows the implementation.

![](bbox=[0.05, 0.4, 0.95, 0.95])