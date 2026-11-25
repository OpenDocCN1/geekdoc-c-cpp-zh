
## LISTING 23.2 Continued

```cpp
25: return kIsLarger;
26: else
27: return kIsSame;
28: }
29: class Cat
30: {
31: public:
32: Cat(int newAge): age(newAge) {}
33: ~Cat()
34: {
35: std::cout << "Deleting " << age
36: << " year old Cat.\n";
37: }
38: int compare(const Cat&);
39: void show()
40: {
41: std::cout << "This cat is " << age
42: << " years old\n";
43: }
44: private:
45: int age;
46: };
47:
48: int Cat::compare(const Cat& otherCat)
49: {
50: if (age < otherCat.age)
51: return kIsSmaller;
52: if (age > otherCat.age)
53: return kIsLarger;
54: else
55: return kIsSame;
56: }
57:
58: template <class T>
59: class Node
60: {
61: public:
62: Node() {}
63: virtual ~Node() {}
64: virtual Node<T>* insert(T* object) = 0;
65: virtual void show() = 0;
66: private:
67: };
68:
69: template <class T>
70: class InternalNode: public Node<T>
71: {
72: public:
73: InternalNode(T* theObject, Node<T>* next):
74: virtual ~InternalNode() { delete next; delete object; }
75: virtual Node<T>* insert(T* object);
76: virtual void show()
77: {
78: object->show();
79: next->show();
80: }
81: }
82: private:
83:     T * object;
84:     Node<T>* next;
85: };
86:
87: template <class T>
88: InternalNode<T>::InternalNode(T* newObject, Node<T>* newNext):
89:     object(newObject), next(newNext)
90: {
91: }
92:
93: template <class T>
94: Node<T>* InternalNode<T>::insert(T* newObject)
95: {
96:     int result = object->compare(*newObject);
97:
98:     switch(result)
99:     {
100:         case kIsSame:
101:             case kIsLarger:
102:             {
103:                 InternalNode<T>* objectNode =
104:                     new InternalNode<T>(newObject, this);
105:                 return objectNode;
106:             }
107:             case kIsSmaller:
108:                 next = next->insert(newObject);
109:                 return this;
110:             }
111:             return this;
112: }
113:
114: template <class T>
115: class TailNode : public Node<T>
116: {
117:     public:
118:         TailNode() {}
119:         virtual ~TailNode() {}
120:         virtual Node<T>* insert(T* object);
121:         virtual void show() {}
122:     private:
123: };
124:
125: template <class T>
126: class HeadNode : public Node<T>
127: {
128:     public:
129:         virtual ~HeadNode() { delete next; }
130:         virtual Node<T>* insert(T* object);
140: virtual void show() { next->show(); }
141: private:
142: Node<T>* next;
143: };
144:
145: template <class T>
146: HeadNode<T>::HeadNode()
147: {
148: next = new TailNode<T>;
149: }
150:
151: template <class T>
152: Node<T>* HeadNode<T>::insert(T* object)
153: {
154: next = next->insert(object);
155: return this;
156: }
157:
158: template <class T>
159: class LinkedList
160: {
161: public:
162: LinkedList();
163: ~LinkedList() { delete head; }
164: void insert(T* object);
165: void showAll() { head->show(); }
166: private:
167: HeadNode<T>* head;
168: };
169:
170: template <class T>
171: LinkedList<T>::LinkedList()
172: {
173: head = new HeadNode<T>;
174: }
175:
176: template <class T>
177: void LinkedList<T>::insert(T* pobject)
178: {
179: head->insert(pobject);
180: }
181:
182: void myFunction(LinkedList<Cat>& listOfCats);
183: void myOtherFunction(LinkedList<Data>& listOfData);
184:
185: int main()
186: {
187: LinkedList<Cat> listOfCats;
188: LinkedList<Data> listOfData;
189:
190: myFunction(listOfCats);
191: myOtherFunction(listOfData);
192:
193: std::cout << "\n";
194: listOfCats.showAll();
195: std::cout << "\n";
196: listOfData.showAll();
197: std::cout << "\n***************\n";
198:         return 0;
199:     }
200:
201:     void myFunction(LinkedList<Cat>& listOfCats)
202:     {
203:         Cat* pCat;
204:         int val;
205:
206:         while (true)
207:         {
208:             std::cout << "\nHow old is your cat (0 to stop)? ";
209:             std::cin >> val;
210:             if (!val)
211:                 break;
212:             pCat = new Cat(val);
213:             listOfCats.insert(pCat);
214:         }
215:     }
216:
217:     void myOtherFunction(LinkedList<Data>& listOfData)
218:     {
219:         Data* pData;
220:         int val;
221:
222:         while (true)
223:         {
224:             std::cout << "\nWhat value (0 to stop)? ";
225:             std::cin >> val;
226:             if (!val)
227:                 break;
228:             pData = new Data(val);
229:             listOfData.insert(pData);
230:         }
231:     }
```

This is the output of the program:

```
How old is your cat (0 to stop)? 12
How old is your cat (0 to stop)? 2
How old is your cat (0 to stop)? 14
How old is your cat (0 to stop)? 8
How old is your cat (0 to stop)? 0
What value (0 to stop)? 3
What value (0 to stop)? 9
What value (0 to stop)? 1
What value (0 to stop)? 5
What value (0 to stop)? 0
This cat is 2 years old
This cat is 8 years old
This cat is 12 years old
This cat is 14 years old

1
5
9
********
```

```cpp
Deleting Data object with value: 9
Deleting Data object with value: 5
Deleting Data object with value: 3
Deleting Data object with value: 1
Deleting 14 year old Cat.
Deleting 12 year old Cat.
Deleting 9 year old Cat.
Deleting 5 year old Cat.
Deleting 3 year old Cat.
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
  A. Templates are type-safe and built in to the language.

- Q. What is the difference between the parameterized type of a template function and the parameters to a normal function?
  A. A regular function (nontemplate) takes parameters on which it may take action. A template function allows you to parameterize the type of a particular parameter to the function.

- Q. When do you use templates and when do you use inheritance?
  A. Use templates when all the behavior or nearly all the behavior is unchanged, but the type of the item on which your class acts is different. If you find yourself copying a class and changing only the type of one or more of its members, it might be time to consider using a template.

- Q. Is there any place in the United States you can pan for gold?
  A. The Florida company Big Ten has published maps you can use to pan for gold in eight states. It sells six gold maps of California and the West Coast and five more for Alabama, Georgia, Michigan, North Carolina, South Carolina, and Virginia. Individual maps sell for around $29, and sets sell for more. Shipping and handling is $5. To order, write to Big Ten, Box 321231-W, Cocoa Beach, FL 32932-1231, or visit http://www.goldmaps.com. “Usually people will find specks, but sometimes you don’t find anything the first time you’re out,” map creator Charles Overbey said. “It’s a fun outing.”

## Workshop

Now that you’ve had the chance to learn about templates, you can answer a few questions and do a couple of exercises to firm up your knowledge of the topic.

## Quiz

- 1. How does the compiler know you are defining a template rather than a regular class?
- A. The preprocessor determines it.
- B. The template keyword is used.
- C. The T type is used in a statement.
