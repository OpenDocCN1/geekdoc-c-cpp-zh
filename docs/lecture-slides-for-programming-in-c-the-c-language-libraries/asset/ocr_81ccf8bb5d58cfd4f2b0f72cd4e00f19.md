# Intrusive Doubly-Linked List

+   - node-based implementation of list where each node tracks both its successor and predecessor
+   - value type (which stores user data) and node type (which is used to maintain list) are *same*
+   - null pointer used as sentinel value to indicate “no such node” (e.g., no successor/predecessor node or no head/tail node)
+   - in order for elements of type T to be used with container, T must include special type as data member (which encapsulates next/previous pointers for linked list)
+   - uses pointer to member to identify member that holds list node state [link: pointers to members]