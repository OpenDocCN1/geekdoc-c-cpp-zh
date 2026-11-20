+   13. a. 2; b. 3; c. 5; d. 21
+   
+   15. a. 10 b. 21 c. -23 d. 2 e. -56
+   
+   17.
+   ```
+   multiply(m, n) = \begin{cases} 0 & \text{if } n = 0 \\ m & \text{if } n = 1 \\ m + multiply(m, n - 1) & \text{otherwise} \end{cases}
+   ```

The base cases are when n = 0 or n = 1. The general case is specified by the option otherwise.

# Chapter 16

+   1. a. true; b. false; c. false; d. false; e. false; f. true; g. true; h. false; i. false; j. true; k. true; l. false; m. false; n. true
+   
+   3. nullptr
+   
+   5. Before deletion, the link field of the third node stores the address of the fourth node. After deletion, the link field of the third node will store the address of the next node, which is the old fifth node. If there was no fifth node, then after deletion, the link field will store the value nullptr. Therefore, after deletion, the link field of the third node is changed. So a pointer to the third node is needed.
+   
+   7. a. false; b. true; c. true; d. true; e. true
+   
+   9. a. current->link->info = 52;
+      b. current = temp->link;
+      c. trail = current->link;
+      d. temp = nullptr;
+      e. temp->link->link->link->info = 36;
+      f. while (current->info != 10)
+         current = current->link;
+   
+   11. a. while (current != nullptr)
+          current = current->link;
+      b. temp = new nodeType;
+          temp->info = 68;
+          temp->link = last;
+          trail->link = temp;
+      c. delete last;
+          trail->link = nullptr;
+          last = trail;
+      d. trail = temp->link;
+          temp->link = trail->link;
+          delete trail;