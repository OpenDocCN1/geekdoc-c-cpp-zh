```
Head=curr;
if(curr->rChild)
{
    tempHead = treeToListRec(curr->rChild);
    Tail = tempHead->lChild;
    curr->rChild = tempHead;
    tempHead->lChild = curr;
}
else
    Tail = curr;
Head->lChild = Tail;
Tail->rChild = Head;
return Head;
}
```

Complexity Analysis: Time Complexity: O(n), Space Complexity: O(n)

# Print all the paths

Print all the paths from the roots to the leaf

Solution: Whenever we traverse a node, we add that node to the list. When we reach a leaf, we print the whole list. When we return from a function, then we remove the element that was added to the list when we entered this function.

# Example 10.19:

```
1. void printList(list<int> L1)
2. {
3.     list<int>::iterator iterB= L1.begin();
4.     list<int>::iterator iterE = L1.end();
5.     while(iterB != iterE)
6.     {
7.         cout<<(*iterB)<<"" " ";
8.         iterB++;
```