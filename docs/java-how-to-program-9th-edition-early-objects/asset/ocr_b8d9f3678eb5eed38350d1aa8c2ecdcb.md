```
```cpp
25 // return reference to data in node
26 T &getData() {
27    return data; // return item in this node
28 } // end method getData
29
30 // return reference to next node in list
31 ListNode< T > &getNext() {
32    return nextNode; // get next node
33 } // end method getNext
34 } // end class ListNode< T >
35
36 // class List definition
37 template< typename T >
38 class List {
39 public:
40 private ListNode< T > *firstNode;
41 private ListNode< T > *lastNode;
42 private String name; // string like "list" used in printing
43
44 // constructor creates empty List with "list" as the name
45 public:
46    List() {
47       this( "list" );
48    } // end List no-argument constructor
49
50 // constructor creates an empty List with a name
51 public List( String ListName ) {
52   name = ListName;
53   firstNode = lastNode = null;
54 } // end List one-argument constructor
55
56 // insert item at front of List
57 public void insertAtFront( T insertItem ) {
58   {
59      if ( isEmpty() ) // firstNode and lastNode refer to same object
60         firstNode = lastNode = new ListNode< T >( insertItem );
61      else // firstNode refers to new node
62         firstNode = new ListNode< T >( insertItem, firstNode );
63   } // end method insertAtFront
64
65 // insert item at end of List
66 public void insertAtBack( T insertItem ) {
67   {
68      if ( isEmpty() ) // firstNode and lastNode refer to same object
69         firstNode = lastNode = new ListNode< T >( insertItem );
70      else // lastNode's next refers to new node
71         lastNode = lastNode.nextNode = new ListNode< T >( insertItem );
72   } // end method insertAtBack
73
74
75
76
```
```