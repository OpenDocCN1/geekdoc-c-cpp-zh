+   16.8 That the operator has been overloaded by the class object

+   16.9 First write a regular, nontemplated version of the function. Then, after testing the function, convert it to a template.

```
16.10 List<int> myList;
```

```
16.11 template <class T>
class Rectangle
{
   private:
      T width;
      T length;
      T area;

   public:
      void setData(T W, T L)
      { width = W; length = L;}
      void calcArea()
      { area = width * length; }
      T getWidth()
      { return width; }
      T getLength()
      { return length; }
      T getArea()
      { return area; }
};
```

# Chapter 17

+   17.1 A data member contains the data stored in the node. A successor pointer points to the next node in the list.

+   17.2 A pointer to the first node in the tree

+   17.3 The successor pointer in the last node will have a value of NULL.

+   17.4 A data structure that contains a pointer to an object of the same data structure type

+   17.5 Appending a node is adding a new node to the end of the list. Inserting a node is adding a new node in a position between two other nodes.

+   17.6 Appending

+   17.7 We need a pointer to the previous node so we can set its successor pointer to the new node.

+   17.8 A) Remove the node from the list without breaking the links created by the next pointers.
+   B) Delete the node from memory.

+   17.9 Because there is probably a node pointing to the node being deleted. Additionally, the node being deleted probably points to another node. These links in the list must be preserved.

+   17.10 The unused memory is never freed, so it could eventually be used up.