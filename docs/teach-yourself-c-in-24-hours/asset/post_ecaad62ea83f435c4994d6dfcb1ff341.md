
## LISTING 19.1 Continued

```
17: // (returns relative position)
18: class Data
19: {
20: public:
21: Data(int newVal):value(newVal) {}
22: Data() {}
23: int compare(const Data&);
24: void show() { std::cout << value << "\n"; }
25: private:
26: int value;
27: };
28: 
29: // Compare is used to decide where in the list
30: // a particular object belongs.
31: int Data::compare(const Data& otherData)
32: {
33: if (value < otherData.value)
34: return kIsSmaller;
35: if (value > otherData.value)
36: return kIsLarger;
37: else
38: return kIsSame;
39: }
40: 
41: // forward declarations
42: class Node;
43: class HeadNode;
44: class TailNode;
45: class InternalNode;
46: 
47: // ADT representing the node object in the list.
48: // Every derived class must override insert and show.
49: class Node
50: {
51: public:
52: Node() {}
53: virtual ~Node() {}
54: virtual Node* insert(Data* data) = 0;
55: virtual void show() = 0;
56: private:
57: };
58: 
59: // This is the node that holds the actual object.
60: // In this case the object is of type Data.
61: // We'll see how to make this more general when
62: // we cover templates.
63: class InternalNode : public Node
64: {
65: public:
66: InternalNode(Data* data, Node* next);
67: virtual ~InternalNode() { delete next; delete data; }
68: virtual Node* insert(Data* data);
69: virtual void show()
70: { data->show(); next->show(); } // delegate!
71: 
72: private:
73: Data* data; // the data itself
74: Node* next; // points to next node in the linked list
75: };
76: 
77: // All the constructor does is to initialize
78: InternalNode::InternalNode(Data* newData, Node* newNext):
79: data(newData), next(newNext)
80: {
81: }
82: 
83: // The meat of the list.
84: // When you put a new object into the list
85: // it is passed to the node which figures out
86: // where it goes and inserts it into the list
87: Node* InternalNode::insert(Data* otherData)
88: {
89: // is the new guy bigger or smaller than me?
90: int result = data->compare(*otherData);
91: 
92: switch (result)
93: {
94: // by convention if it is the same as me it comes first
95: case kIsSame: // fall through
96: case kIsLarger: // new data comes before me
97: {
98: InternalNode* dataNode =
99: new InternalNode(otherData, this);
100: return dataNode;
101: }
102: 
103: // it is bigger than I am so pass it on to the next
104: // node and let IT handle it.
105: case kIsSmaller:
106: next = next->insert(otherData);
107: return this;
108: }
109: return this; // appease the compiler
110: }
111: 
112: // Tail node is just a sentinel
113: class TailNode : public Node
114: {
115: public:
116: TailNode() {}
117: virtual ~TailNode() {}
118: virtual Node* insert(Data* data);
119: virtual void show() {}
120: 
121: private:
122: 
123: // If data comes to me, it must be inserted before me
124: // as I am the tail and NOTHING comes after me
125: Node* TailNode::insert(Data* data)
126: {
127: InternalNode* dataNode = new InternalNode(data, this);
128: return dataNode;
129: }
130: 
131: // Head node has no data, it just points
132: // to the very beginning of the list
133: class HeadNode : public Node
```

## LISTING 19.1 Continued

```
134: {
135: public:
136: HeadNode();
137: virtual ~HeadNode() { delete next; }
138: virtual Node* insert(Data* data);
139: virtual void show() { next->show(); }
140: private:
141: Node* next;
142: };
143:
144: // As soon as the head is created
145: // it creates the tail
146: HeadNode::HeadNode()
147: {
148: next = new TailNode;
149: }
150:
151: // Nothing comes before the head so just
152: // pass the data on to the next node
153: Node* HeadNode::insert(Data* data)
154: {
155: next = next->insert(data);
156: return this;
157: }
158:
159: // I get all the credit and do none of the work
160: class LinkedList
161: {
162: public:
163: LinkedList();
164: ~LinkedList() { delete head; }
165: void insert(Data* data);
166: void showAll() { head->show(); }
167: private:
168: HeadNode* head;
169: };
170:
171: // At birth, I create the head node
172: // It creates the tail node
173: // So an empty list points to the head which
174: // points to the tail and has nothing between
175: LinkedList::LinkedList()
176: {
177: head = new HeadNode;
178: }
179:
180: // Delegate, delegate, delegate
181: void LinkedList::insert(Data* pdata)
182: {
183: head->insert(pdata);
184: }
185:
186: // test driver program
187: int main()
188: {
189: Data* pData;
190: int val;
191: LinkedList ll;
192:
193: // ask the user to produce some values
194: // put them in the list
195: while (true)
196: {
197: std::cout << "What value (0 to stop)? ";
198: std::cin >> val;
199: if (!val)
200: break;
201:
202: pData = new Data(val);
203: ll.insert(pData);
204: }
205:
206: // now walk the list and show the data
207: ll.showAll();
208: return 0; // ll falls out of scope and is destroyed!
209: }
```

When you run the LinkedList program, enter a series of numeric values one at a time. These values are used as the data stored in each linked list node. After you have entered as many values as you want, choose 0 to end input. The nodes in the linked list are displayed in ascending numeric order, as in this example:

```
What value? (0 to stop): 5
What value? (0 to stop): 8
What value? (0 to stop): 3
What value? (0 to stop): 9
What value? (0 to stop): 2
What value? (0 to stop): 10
What value? (0 to stop): 0
2
3
5
8
9
10
```

The first thing to note is the enumerated constant (line 12), which provides three constant values: kIsSmaller, kIsLarger, and kIsSame. Every object that might be held in this linked list must support a compare() member function. These constants are the result value returned by this function.

The Data class is created on lines 18-27, and the compare() function is implemented on lines 31-39. A Data object holds a value and can compare itself with other Data objects. It also supports a show() member function to display the value of the Data object.

The easiest way to understand the workings of the linked list is to step through an example of using one. On line 187, the main program is declared; on line 189, a pointer to a Data object is declared; and on line 191, a linked list is defined.

When the linked list is created, the constructor on line 175 is called. The only work done in the constructor is to allocate a HeadNode object and to assign that object's address to the pointer held in the linked list (line 177).

This allocation of a HeadNode invokes the HeadNode constructor shown on line 146. This in turn allocates a TailNode and assigns its address to the head node's next pointer. The creation of the TailNode calls the TailNode constructor shown on line 116, an inline function that does nothing.

Thus, by the simple act of allocating a linked list on the stack, the list is created, a head and a tail node are created and their relationship is established, as illustrated in Figure 19.2.

Continuing in the main() function, line 195 uses while(true) for an infinite loop. The user is prompted for values to add to the linked list. The code on line 199 evaluates the value entered. If the value is 0, execution of the program breaks out of the loop.

FIGURE 19.2 The linked list after its creation.

![](img/edf6bc96416225d5333d1b5ac6bd8347_308_0.png)

If the value is not 0, a new Data object is created and inserted into the list (lines 201–202).

For illustration purposes, assume the user runs the program and enters the value 15. This invokes the insert() member function on line 202.

The linked list immediately delegates responsibility for inserting the object to its head node. This invokes the function insert() on line 153. The head node immediately passes the responsibility to whichever node its next variable points to. In this first case, it is pointing to the tail node. (When the head node was born, it created a link to a tail node.) This invokes the function insert() on line 125.

TailNode::insert() knows that the object it has been handed must be inserted immediately before itself, so the new object will be placed in the list right before the
