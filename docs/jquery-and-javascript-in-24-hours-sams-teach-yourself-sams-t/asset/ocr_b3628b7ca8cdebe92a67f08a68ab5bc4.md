```
//
// A node to hold objects of type Data.
class InternalNode : public Node
{
public:
InternalNode(Data* data, Node* next);
virtual ~InternalNode() { delete next; delete data; }
virtual Node* insert(Data* data);
virtual void show();
{ data->show(); next->show(); } // delegate!
}
private:
Data* data; // the data itself
Node* next; // points to next node in the linked list
};
// a simple constructor
InternalNode::InternalNode(Data* newData, Node* newNext):
data(newData), next(newNext)
{
}
// A function to store a new object in the list.
// The object is passed to the node which figures out
// where it goes and inserts it into the list.
Node* InternalNode::insert(Data* otherData)
{
// is the new object bigger or smaller than me?
int result = data->compare(*otherData);

switch (result)
{
// if it is the same as me it goes first
case KIsSame: // fall through
case KIsLarger: // new data comes before me
{
InternalNode* dataNode =
new InternalNode(otherData, this);
return dataNode;
}
// it is bigger, so pass it on to the next
// node and let it handle it.
case KIsSmaller:
next = next->insert(otherData);
return this;
}
}
```