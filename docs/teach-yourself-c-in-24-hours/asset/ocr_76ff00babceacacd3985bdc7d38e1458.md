# LISTING 19.1 Continued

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
171: // At birth, i create the head node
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
```