```
```cpp
public:
  ~InternalNode() { delete next; delete object; }
  virtual Node<T>* insert(T * object);
  virtual void show()
  {
    object->show();
    next->show();
  } // delegate!
private:
  T* object; // the Object itself
  Node<T>* next; // points to next node in the linked list
};
// All the constructor does is initialize
template <class T>
InternalNode<T>::InternalNode(T* newObject, Node<T>* newNext):
  object(newObject), next(newNext)
{
}
// the meat of the list
// When you put a new object into the list
// it is passed to the node which figures out
// where it goes and inserts it into the list
template <class T>
Node<T>* InternalNode<T>::insert(T* newObject)
{
  // is the new guy bigger or smaller than me?
  int result = object->compare(*newObject);
  switch(result)
  {
    // by convention if it is the same as me it comes first
    case kIsSame: // fall through
    case kIsLarger: // new object comes before me
    {
      InternalNode<T>* objectNode =
        new InternalNode<T>(newObject, this);
      return objectNode;
    }
    // it is bigger than I am so pass it on to the next
    // node and let HIM handle it.
    case kIsSmaller:
      next = next->insert(newObject);
      return this;
    return this; // appease MSC
}
// Tail node is just a sentinel
template <class T>
class TailNode : public Node<T>
{
public:
  TailNode() {}
  virtual ~TailNode() {}
  virtual Node<T>* insert(T * object);
  virtual void show() { }
```
```