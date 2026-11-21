```
143         std::cout << "\\n\\n";
144     } // end function print
145
146     private:
147     ListNode< NODETYPE > *firstPtr; // pointer to first node
148     ListNode< NODETYPE > *lastPtr; // pointer to last node
149
150     // utility function to allocate new node
151     ListNode< NODETYPE > *getNewNode( const NODETYPE &value )
152     {
153         return new ListNode< NODETYPE >( value );
154     } // end function getNewNode
155
156 }; // end class List
157
158 #endif
```

Fig. 19.5 | List class-template definition. (Part 4 of 4)

# Member Function insertAtFront

Over the next several pages, we discuss each of the member functions of class List in detail. Function insertAtFront (Fig. 19.5, lines 43–54) places a new node at the front of the list. The function consists of several steps:

+   1. Call function getNewNode (line 45), passing it value, which is a constant reference to the node value to be inserted.
+   
+   2. Function getNewNode (lines 152–155) uses operator new to create a new list node and return a pointer to this newly allocated node, which is assigned to newPtr in insertAtFront (line 45).
+   
+   3. If the list is empty (line 47), firstPtr and lastPtr are set to newPtr (line 48)—i.e., the first and last node are the same node.
+   
+   4. If the list is not empty (line 49), then the node pointed to by newPtr is threaded into the list by copying firstPtr to newPtr->nextPtr (line 51), so that the new node points to what used to be the first node of the list, and copying newPtr to firstPtr (line 52), so that firstPtr now points to the new node.

Figure 19.6 illustrates function insertAtFront. Part (a) shows the list and the new node before calling insertAtFront. The dashed arrows in part (b) illustrate Step 4 of the insertAtFront operation that enables the chain containing 12 to become the new list front.

# Member Function insertAtBack

Function insertAtBack (Fig. 19.5, lines 57–68) places a new node at the back of the list. The function consists of several steps:

+   1. Call function getNewNode (line 59), passing it value, which is a constant reference to the node value to be inserted.
+   
+   2. Function getNewNode (lines 152–155) uses operator new to create a new list node and return a pointer to this newly allocated node, which is assigned to newPtr in insertAtBack (line 59).