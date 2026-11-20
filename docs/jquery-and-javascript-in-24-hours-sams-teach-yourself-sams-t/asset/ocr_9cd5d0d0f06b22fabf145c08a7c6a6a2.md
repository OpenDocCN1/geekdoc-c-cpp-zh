```
143: // I get all the credit and do none of the work
144: class linkedList
145: {
146: public:
147: LinkedList();
148: ~LinkedList() { delete head; }
150: void insert(Data* data);
151: void showAll() { head->show(); }
152: private:
153: HeadNode* head;
154: };
155:
156: // At birth, I create the head node, which creates
157: // the tail node.
158: LinkedList::LinkedList()
159: {
160: head = new HeadNode;
161: }
162:
163: // Delegate to a head node
164: void linkedList::insert(Data* pData)
165: {
166: head->insert(pData);
167: }
168:
169: // put all these classes to the test
170: int main()
171: {
172: Data* pData;
173: int val;
174: LinkedList ll;
175:
176: // store user values in a linked list
177: while (true)
178: {
179: std::cout << "What value (0 to stop)? ";
180: std::cin >> val;
181: if (val)
182: break;
183: pData = new Data(val);
184: ll.insert(pData);
185: }
186:
187: // display the list
188: ll.showAll();
189: return 0;
190: }
```