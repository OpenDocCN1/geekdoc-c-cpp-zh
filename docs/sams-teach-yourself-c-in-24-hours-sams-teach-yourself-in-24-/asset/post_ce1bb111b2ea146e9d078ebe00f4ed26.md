
## LISTING 23.2 Continued

```
25: return kIsLarger;
26: else
27: return kIsSame;
28: }
29:
30: class Cat
31: {
32: public:
33: Cat(int newAge) : age(newAge) {}
34: ~Cat()
35: {
36: std::cout << "Deleting " << age
37: << " year old Cat.\n";
38: }
39: int compare(const Cat&);
40: void show()
41: {
42: std::cout << "This cat is " << age
43:<< " years old\n";
44: }
45: private:
46: int age;
47: };
48:
49: int Cat::compare(const Cat& otherCat)
50: {
51: if (age < otherCat.age)
52: return kIsSmaller;
53: if (age > otherCat.age)
54: return kIsLarger;
55: else
56: return kIsSame;
57: }
58:
59: template <class T>
60: class Node
61: {
62: public:
63: Node() {}
64: virtual ~Node() {}
65: virtual Node<T>* insert(T* object) = 0;
66: virtual void show() = 0;
67: private:
68: };
69:
70: template <class T>
71: class InternalNode : public Node<T>
72: {
73: public:
74: InternalNode(T* theObject, Node<T>* next);
75: virtual ~InternalNode() { delete next; delete object; }
76: virtual void show()
77: {
78: object->show();
79: next->show();
80: }
81: }
82: private:
83: T* object;
84: Node<T>* next;
85: };
86:
87: template <class T>
88: InternalNode<T>::InternalNode(T* newObject, Node<T>* newNext) :
89: object(newObject), next(newNext)
90: {
91: }
92:
93: template <class T>
94: Node<T>* InternalNode<T>::insert(T* newObject)
95: {
96: int result = object->compare(*newObject);
97:
98: switch(result)
99: {
100: case kIsSame:
101: case kIsLarger:
102: {
103: InternalNode<T>* objectNode =
104: new InternalNode<T>(newObject, this);
105: return objectNode;
106: }
107: case kIsSmaller:
108: {
109: next = next->insert(newObject);
110: return this;
111: }
112: }
113:
114: template <class T>
115: class TailNode : public Node<T>
116: {
117: public:
118: TailNode() {}
119: virtual ~TailNode() {}
120: virtual Node<T>* insert(T* object);
121: virtual void show() {}
122:
123: private:
124: };
125:
126: template <class T>
127: Node<T>* TailNode<T>::insert(T* object)
128: {
129: InternalNode<T>* objectNode =
130: new InternalNode<T>(object, this);
131: return objectNode;
132: }
133:
134: template <class T>
135: class HeadNode : public Node<T>
136: {
137: public:
138: HeadNode();
139: virtual ~HeadNode() { delete next; }
140: virtual Node<T>* insert(T* object);
141: virtual void show() { next->show(); }
142: private:
143: Node<T>* next;
144: };
145:
146: template <class T>
147: HeadNode<T>::HeadNode()
148: {
149: next = new TailNode<T>;
150: }
151:
152: template <class T>
153: Node<T>* HeadNode<T>::insert(T* object)
154: {
155: next = next->insert(object);
156: return this;
157: }
158:
159: template <class T>
160: class LinkedList
161: {
162: public:
163: LinkedList();
164: ~LinkedList() { delete head; }
165: void insert(T* object);
166: void showAll() { head->show(); }
167: private:
168: HeadNode<T>* head;
169: };
170:
171: template <class T>
172: LinkedList<T>::LinkedList()
173: {
174: head = new HeadNode<T>;
175: }
176:
177: template <class T>
178: void LinkedList<T>::insert(T* pObject)
179: {
180: head->insert(pObject);
181: }
182:
183: void myFunction(LinkedList<Cat>& listOfCats);
184: void myOtherFunction(LinkedList<Data>& listOfData);
185:
186: int main()
187: {
188: LinkedList<Cat> listOfCats;
189: LinkedList<Data> listOfData;
190:
191: myFunction(listOfCats);
192: myOtherFunction(listOfData);
193:
194: std::cout << "\n";
195: listOfCats.showAll();
196: std::cout << "\n";
197: listOfData.showAll();
198: std::cout << "\n************************\n";
199: return 0;
200: }
201:
202: void myFunction(LinkedList<Cat>& listOfCats)
203: {
204: Cat *pCat;
205: int val;
206:
207: while (true)
208: {
209: std::cout << "How old is your cat (0 to stop)? ";
210: std::cin >> val;
211: if (!val)
212: break;
213: pCat = new Cat(val);
214: listOfCats.insert(pCat);
215: }
216: }
217:
218: void myOtherFunction(LinkedList<Data>& listOfData)
219: {
220: Data* pData;
221: int val;
222:
223: while (true)
224: {
225: std::cout << "What value (0 to stop)? ";
226: std::cin >> val;
227: if (!val)
228: break;
229: pData = new Data(val);
230: listOfData.insert(pData);
231: }
232: }
```

```
How old is your cat (0 to stop)? 12
How old is your cat (0 to stop)? 2
How old is your cat (0 to stop)? 14
How old is your cat (0 to stop)? 6
How old is your cat (0 to stop)? 0
What value (0 to stop)? 3
What value (0 to stop)? 9
What value (0 to stop)? 1
What value (0 to stop)? 5
What value (0 to stop)? 0
This cat is 2 years old
This cat is 6 years old
This cat is 12 years old
This cat is 14 years old
1
3
5
9
**********
Deleting Data object with value: 9
Deleting Data object with value: 5
Deleting Data object with value: 3
Deleting Data object with value: 1
Deleting 14 year old Cat.
Deleting 12 year old Cat.
Deleting 6 year old Cat.
Deleting 2 year old Cat.
```

This code is much like the previous example, but this time we pass the LinkedList objects by reference to their respective functions for processing.

A pointer to a Cat object is created on line 203. After the cat's age is input by the user on line 208, a new Cat object is created and its address is assigned to the pointer.

The linked list's insert() member function is called with the Cat pointer, causing the object referenced by that pointer to be inserted in the list.

The same process is followed in lines 219-230, but this time to add a Data object to the list.

This is a powerful feature. After the lists are instantiated, they can be treated as fully defined types, passed into functions, and returned as values.

## Summary

C++ is a popular language to use when creating programming languages. As you are introduced to features such as templates, the reason becomes clear. C++ exposes the building blocks of the language to modification.

Templates enable the functionality of a class to be adapted to more than one data type without repeating code for each type.

With templates, code can be written in the abstract that applies to multiple types of data.

## Q&A

- Q. Why use templates when macros will do?

- A. Templates are type-safe and built in to the language.

- Q. What is the difference between the parameterized type of a template function and the parameters to a normal function?

A. A regular function (nontemplate) takes parameters on which it may take action. A template function allows you to parameterize the type of a particular parameter to the function.

Q. When do you use templates and when do you use inheritance?

A. Use templates when all the behavior or nearly all the behavior is unchanged, but the type of the item on which your class acts is different. If you find yourself copying a class and changing only the type of one or more of its members, it might be time to consider using a template.

Q. Is there any place in the United States you can pan for gold?

A. The Florida company Big Ten has published maps you can use to pan for gold in eight states. It sells six gold maps of California and the West Coast and five more for Alabama, Georgia, Michigan, North Carolina, South Carolina, and Virginia.

Individual maps sell for around $29, and sets sell for more. Shipping and handling is $5.

To order, write to Big Ten, Box 321231-W, Cocoa Beach, FL 32932-1231, or visit http://www.goldmaps.com.

"Usually people will find specks, but sometimes you don't find anything the first time you're out," map creator Charles Overbey said. "It's a fun outing."

## Workshop

Now that you've had the chance to learn about templates, you can answer a few questions and do a couple of exercises to firm up your knowledge of the topic.

## Quiz

- 1. How does the compiler know you are defining a template rather than a regular class?

- A. The preprocessor determines it.

- B. The `template` keyword is used.

- C. The T type is used in a statement.
