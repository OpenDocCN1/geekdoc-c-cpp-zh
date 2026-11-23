must be set. It gets more complex if only a priority node referencing a document with a lower priority exists. Here, the document must be inserted before all documents with the same priority as the priority node. To get the first document of the same priority, a while loop iterates through all linked list nodes, using the Previous property, until a linked list node is reached that has a different priority. This way, you know the position where the document must be inserted, and the priority node can be set:

```
private void AddDocumentToPriorityNode(Document doc, int priority)
{
    if (priority > 9 || priority < 0)
        throw new ArgumentException("Priority must be between 0 and 9*");
    if (_priorityNodes[priority].Value == null)
    {
        --priority;
        if (priority < 0)
        {
            // check for the next lower priority
            AddDocumentToPriorityNode(doc, priority);
        }
        else // now no priority nodes exist with the same priority or lower
        {
            // add the new document to the end
            _documentList.AddLast(doc);
            _priorityNodes[doc.Priority] = _documentList.Last;
        }
        return;
    }
    else // a priority node exists
    {
        LinkedListNode<Document> prioNode = _priorityNodes[priority];
        if (priority == doc.Priority)
        {
            // priority node with the same priority exists
            documentList.AddAfter(prioNode, doc);
        }
        // set the priority node to the last document with the same priority
        _priorityNodes[doc.Priority] = prioNode.Next;
    }
    else // only priority node with a lower priority exists
    {
        // get the first node of the lower priority
        LinkedListNode<Document> firstPrioNode = prioNode;
        while (firstPrioNode.Previous.Value != null &&
            firstPrioNode.Previous.Value.Priority == prioNode.Value.Priority)
        {
            firstPrioNode = prioNode.Previous;
        }
        documentList.AddBefore(firstPrioNode, doc);
        // set the priority node to the new value
        _priorityNodes[doc.Priority] = firstPrioNode.Previous;
    }
}
```

Now only simple methods are left for discussion. DisplayAllNodes does a foreach loop to display the priority and the title of every document to the console.

The method GetDocument returns the first document (the document with the highest priority) from the linked list and removes it from the list:

```
public void DisplayAllNodes()
{
    foreach (Document doc in documentList)
```