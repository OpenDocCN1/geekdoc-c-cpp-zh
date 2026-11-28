```
LISTING 23.2 Continued
140:     virtual void show() { next->show(); }
141:     private:
142:         Node<T>* next;
143:     };
144:
145:     template <class T>
146:     HeadNode<T>::HeadNode()
147:     {
148:         next = new TailNode<T>;
149:     }
150:
151:     template <class T>
152:     Node<T>* HeadNode<T>::insert(T* object)
153:     {
154:         next = next->insert(object);
155:         return this;
156:     }
157:
158:     template <class T>
159:     class LinkedList
160:     {
161:     public:
162:         LinkedList();
163:         ~LinkedList() { delete head; }
164:         void insert(T* object);
165:         void showAll() { head->show(); }
166:
167:     private:
168:         HeadNode<T>* head;
169:     };
170:
171:     template <class T>
172:     LinkedList<T>::LinkedList()
173:     {
174:         head = new HeadNode<T>;
175:     }
176:
177:     template <class T>
178:     void LinkedList<T>::insert(T* pObject)
179:     {
180:         head->insert(pObject);
181:     }
182:
183:     void myFunction(LinkedList<Cat>& listOfCats);
184:     void myOtherFunction(LinkedList<Data>& listOfData);
185:
186:     int main()
187:     {
188:         LinkedList<Cat> listOfCats;
189:         LinkedList<Data> listOfData;
190:
191:         myFunction(listOfCats);
192:         myOtherFunction(listOfData);
193:
194:         std::cout << "\n";
195:         listOfCats.showAll();
196:         std::cout << "\n\n";
197:         std::cout << "\n********************\n";
```