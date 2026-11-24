happening and showing the linked list as it appears after the execution of the statement.

```
head = new NodeType;
```

A dynamic variable of type NodeType is created. The pointer to this new node is stored into head. Variable head is the external pointer to the list we are building.

![](bbox=[0.11, 0.23, 0.3, 0.29])

```
head -> component = 12.8;
```

The value 12.8 is stored into the component member of the first node.

![](bbox=[0.11, 0.36, 0.3, 0.42])

```
newNodePtr = new NodeType;
```

A dynamic variable of type NodeType is created. The pointer to this new node is stored into newNodePtr.

![](bbox=[0.11, 0.5, 0.54, 0.56])

```
newNodePtr -> component = 45.2;
```

The value 45.2 is stored into the component member of the new node.

![](bbox=[0.11, 0.64, 0.54, 0.69])

```
head -> link
newNodePtr;
```

The pointer to the new node containing 45.2 in its component member is copied into the link member of *head. Variable newNodePtr still points to this new node. The node can be accessed either as *newNodePtr or as *(head -> link).