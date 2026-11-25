```
215: // It creates the tail node
216: // So an empty list points to the head which
217: // points to the tail and has nothing between
218: template class T>
219: LinkedList<T>::LinkedList()
220: {
221: head = new HeadNode<T>;
222: }
223: }
224: // Delegate, delegate, delegate
225: template class T>
226: void LinkedList<T>::insert(T* pObject)
227: {
228: head->insert(pObject);
229: }
230: }
231: // test driver program
232: int main()
233: {
234: Cat* pCat;
235: Data* pData;
236: int val;
237: LinkedList<Cat*> listOfCats;
238: LinkedList<Data> listOfData;
239: // ask the user to produce some values
240: // put them in the list
241: while (true)
242: {
243: std::cout << "What value (0 to stop)? ";
244: std::cin >> val;
245: if (ival)
246: break;
247: }
248: pCat = new Cat(val);
249: pData = new Data(val);
250: listOfCats.insert(pCat);
251: listOfData.insert(pData);
252: }
253: // now walk the list and show the Object
254: std::cout << " " << "n";
255: listOfCats.showAll();
256: std::cout << " " << "n";
257: listOfData.showAll();
258: std::cout << " " << "n";
259: std::cout << "**************n";
260: return 0; // The lists fall out of scope and are destroyed!
261: }
```

The ParamList program asks for a series of values that will be used to set the ages of Cat objects. It then uses the same values to create Data objects. The objects are sorted by the integer value they hold in ascending order. Here's the output for a run where 5, 13, 2, 9, and 7 were the values entered.

```
What value (0 to stop)? 5
What value (0 to stop)? 13
What value (0 to stop)? 2
What value (0 to stop)? 9
What value (0 to stop)? 7
```