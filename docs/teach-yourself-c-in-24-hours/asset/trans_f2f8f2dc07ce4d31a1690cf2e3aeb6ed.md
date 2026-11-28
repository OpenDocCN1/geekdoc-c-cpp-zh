
## 清单 22.3 续

```
50: String::String(int newLen)
51: {
52:   string = new char[newLen + 1];
53:   int i;
54:   for (i = 0; i <= newLen; i++)
55:     string[i] = '\0';
56:   len = newLen;
57:   // std::cout << "\tString(int) constructor\n";
58:   // constructorCount++;
59: }
60:
61: // Converts a character array to a String
62: String::String(const char* const cString)
63: {
64:   len = strlen(cString);
65:   string = new char[len + 1];
66:   int i;
67:   for (i = 0; i < len; i++)
68:     string[i] = cString[i];
69:   string[len] = '\0';
70:   // std::cout << "\tString(char*) constructor\n";
71:   // constructorCount++;
72: }
73:
74: // copy constructor
75: String::String(const String& rhs)
76: {
77:   len = rhs.getLen();
78:   string = new char[len + 1];
79:   int i;
80:   for (i = 0; i < len; i++)
81:     string[i] = rhs[i];
82:   string[len] = '\0';
83:   // std::cout << "\tString(String&) constructor\n";
84:   // constructorCount++;
85: }
86:
87: // destructor, frees allocated memory
88: String::~String ()
89: {
90:   delete [] string;
91:   len = 0;
92:   // std::cout << "\tString destructor\n";
93: }
94:
95: String& String::operator=(const String& rhs)
96: {
97:   if (this == &rhs)
98:     return *this;
99:   delete [] string;
100:   len = rhs.getLen();
101:   string = new char[len + 1];
102:   int i;
103:   for (i = 0; i < len; i++)
104:     string[i] = rhs[i];
105:   string[len] = '\0';
106:   return *this;
107:   // std::cout << "\tString operator=()\n";
108: }
109: //non constant offset operator, returns
110: // reference to character so it can be changed
111: char &String::operator[](int offset)
112: {
113: if (offset > len)
114: return string[len - 1];
115: else
116: return string[offset];
117: }
118: 
119: // constant offset operator for use
120: // on const objects (see copy constructor!)
121: char String::operator[](int offset) const
122: {
123: if (offset > len)
124: return string[len - 1];
125: else
126: return string[offset];
127: }
128: 
129: // creates a new string by adding current
130: // string to rhs
131: String String::operator+(const String& rhs)
132: {
133: int totalen = len + rhs.getLen();
134: String temp(totalen);
135: int i, j;
136: for (i = 0; i < len; i++)
137: temp[i] = string[i];
138: for (j = 0; j < rhs.getLen(); j++, i++)
139: temp[i] = rhs[j];
140: temp[totalen] = '\0';
141: return temp;
142: }
143: 
144: // changes current string, returns nothing
145: void String::operator+=(const String& rhs)
146: {
147: int rhslen = rhs.getLen();
148: int totalLen = len + rhslen;
149: String temp(totalLen);
150: int i, j;
151: for (i = 0; i < len; i++)
152: temp[i] = string[i];
153: for (j = 0; j < rhs.getLen(); j++, i++)
154: temp[i] = rhs[i - len];
155: temp[totalLen] = '\0';
156: *this = temp;
157: }
158: 
159: // int String::ConstructorCount = 0;
160: 
161: std::ostream& operator<<(std::ostream& stream,
162: String& newString)
163: {
164: stream << newString.getString();
165:     return stream;
166: }
167:
168: class pAddress
169: {
170:     public:
171:         pAddress(SERVICE newService,
172:             const String& newAddress,
173:             const String& newDisplay):
174:             service(newService),
175:             addressString(newAddress),
176:             displayString(newDisplay)
177:         {}
178:         // pAddress(String, String);
179:         // pAddress();
180:         pAddress(const pAddress&);
181:         ~pAddress(){}
182:         friend std::ostream& operator<<(
183:             std::ostream& stream, pAddress& address);
184:         String& getDisplayString()
185:         { return displayString; }
186:     private:
187:         SERVICE service;
188:         String addressString;
189:         String displayString;
190: };
191:
192: std::ostream& operator<<
193:     ( std::ostream& stream, pAddress& address)
194: {
195:     stream << address.getDisplayString();
196:     return stream;
197: }
198:
199: class PostMasterMessage
200: {
201:     public:
202:         // PostMasterMessage();
203:         PostMasterMessage(const pAddress& newSender,
204:             const pAddress& newRecipient,
205:             const String& newSubject,
206:             const pDate& newCreationDate);
207:         ~PostMasterMessage(){}
208:
209:         void Edit(); // invokes editor on this message
210:
211:         pAddress& getSender() { return sender; }
212:         pAddress& getRecipient() { return recipient; }
213:         String& getSubject() { return subject; }
214:         // void setSender(pAddress& );
215:         // other member accessors
216:
217:         // operator functions here, including operator equals
218:         // and conversion routines to turn PostMaster messages
219:         // into messages of other formats.
220:
224:private:
225:    pAddress sender;
226:    pAddress recipient;
227:    String subject;
228:    pDate creationDate;
229:    pDate lastModDate;
230:    pDate receiptDate;
231:    pDate firstReadDate;
232:    pDate lastReadDate;
233: };
234:
235: PostMasterMessage::PostMasterMessage(
236:     const pAddress& newSender,
237:     const pAddress& newRecipient,
238:     const String& newSubject,
239:     const pDate& newCreationDate):
240:     sender(newSender),
241:     recipient(newRecipient),
242:     subject(newSubject),
243:     creationDate(newCreationDate),
244:     lastModDate(newCreationDate),
245:     firstReadDate(0),
246:     lastReadDate(0)
247: {
248:     std::cout << "Postmaster message created. \n";
249: }
250:
251: void PostMasterMessage::Edit()
252: {
253:     std::cout << "Postmaster message edit function called\n";
254: }
255:
256:
257: int main()
258: {
259:     pAddress sender(
260:         PostMaster, "james@example.com", "James");
261:     pAddress recipient(
262:         PostMaster, "sharon@example.com", "Sharon");
263:     PostMasterMessage postMasterMessage(
264:         sender, recipient, "Greetings", 0);
265:     std::cout << "Message review... \n";
266:     std::cout << "From:" <<
267:         << postMasterMessage.getSender() << "\n";
268:     std::cout << "To:" <<
269:         << postMasterMessage.getRecipient() << "\n";
270:     std::cout << "Subject:" <<
271:         << postMasterMessage.getSubject() << "\n";
272:     return 0;
273: }
```

Here's the output:

```
Postmaster message created.
Message review...
From: James
To: Sharon
Subject: Greetings
```

在第 4 行，pDate 被类型定义为无符号长整型。将日期存储为长整型并不罕见，通常表示自某个任意起始日期（例如 1900 年 1 月 1 日）以来的秒数。在此程序中，这是一个占位符；你最终会期望将 pDate 转换为一个真正的类。

在第 6–7 行，定义了一个枚举常量 SERVICE，以使地址对象能够跟踪它们是什么类型的地址，包括 PostMaster、Gmail 等等。

第 9–167 行展示了 String 的接口和实现，与你在前几章中看到的大致相同。String 类被用于所有消息类中的多个成员变量以及消息所用的各种其他类中，因此它在你的程序中至关重要。一个完整且健壮的 String 类对于使你的消息类完整将是必不可少的。

在第 169–191 行，声明了 pAddress 类。这仅代表该类的基本功能，你可以在程序被更好地理解后再对其进行充实。这些对象代表每条消息中的基本组件：发件人地址和收件人地址。一个功能齐全的 pAddress 对象将能够处理消息转发、回复等等。

pAddress 对象的工作是跟踪其服务的显示字符串和内部路由字符串。你设计中一个悬而未决的问题是：是应该只有一个 pAddress 对象，还是应该为每种服务类型子类化。目前，服务被跟踪为每个 pAddress 对象的成员变量中的枚举常量。

第 200–233 行展示了 PostMasterMessage 类的接口。在这个特定的清单中，这个类是独立的，但很快你就会希望将其纳入继承层次结构。当你重新设计它以继承自 Message 时，一些成员变量可能会移动到基类中，一些成员函数可能会成为基类成员函数的覆盖。

要使这个类功能齐全，还需要各种其他构造函数、访问器和其他成员函数。请注意，这个清单所说明的是，在编写一个简单的驱动程序来测试你的一些假设之前，你的类不必 100% 完整。

在第 251–254 行，Edit() 函数被打了桩，仅包含足够的细节来指示在该类完全运行后，编辑功能将放置的位置。

第 257–273 行代表驱动程序。目前，这个程序只不过是调用几个访问器函数和 operator<< 重载。
