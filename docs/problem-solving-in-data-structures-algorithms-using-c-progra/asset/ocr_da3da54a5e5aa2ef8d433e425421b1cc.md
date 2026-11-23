```
int HashFind(hashPtr hTable, int value)
{
    ptrList possition;
    int index = ComputeHash(value, hTable->tableSize);
    possition = hTable->listArray[index];
    while (possition && possition->value != value)
    {
        possition = possition->next;
    }
    return !(possition == NULL);
}
```

```
void HashInsert(hashPtr hTable, int value)
{
    int index = ComputeHash(value, hTable->tableSize);
    ptrList tempPtr = (ptrList)malloc(sizeof(listNode_t));
    tempPtr->value = value;
    tempPtr->next = hTable->listArray[index];
    hTable->listArray[index] = tempPtr;
}
```

```
int HashDelete(hashPtr hTable, int value)
{
    ptrList currNode, nextNode;
    int index = ComputeHash(value, hTable->tableSize);
    currNode = hTable->listArray[index];

    if (currNode && currNode->value == value)
    {
        hTable->listArray[index] = currNode->next;
        free(currNode);
        return 1;
    }
    while (currNode)
    {
        nextNode = currNode->next;
    }
```