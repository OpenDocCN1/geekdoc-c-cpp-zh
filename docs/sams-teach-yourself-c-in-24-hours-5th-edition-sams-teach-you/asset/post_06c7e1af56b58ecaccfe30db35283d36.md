
## LISTING 22.3 Continued

```
50: String::String(int newLen)
51: {
52:     string = new char[newLen + 1];
53:     int i;
54:     for (i = 0; i < newLen; i++)
55:         string[i] = '\0';
56:     len = newLen;
57:     // std::cout << "\tString(int) constructor\n";
58:     // constructorCount++;
59: }
60: 
61: // Converts a character array to a String
62: String::String(const char* const cString)
63: {
64:     len = strlen(cString);
65:     string = new char[len + 1];
66:     int i;
67:     for (i = 0; i < len; i++)
68:         string[i] = cString[i];
69:     string[len] = '\0';
70:     // std::cout << "\tString(char*) constructor\n";
71:     // constructorCount++;
72: }
73: 
74: // copy constructor
75: String::String(const String &rhs)
76: {
77:     len = rhs.getLen();
78:     string = new char[len + 1];
79:     int i;
80:     for (i = 0; i < len; i++)
81:         string[i] = rhs[i];
82:     string[len] = '\0';
83:     // std::cout << "\tString(String&) constructor\n";
84:     // constructorCount++;
85: }
86: 
87: // destructor, frees allocated memory
88: String::~String()
89: {
90:     delete [] string;
91:     len = 0;
92:     // std::cout << "\tString destructor\n";
93: }
94: 
95: String& String::operator=(const String &rhs)
96: {
97:     if (this == &rhs)
98:         return *this;
99:     delete [] string;
100:    len = rhs.getLen();
101:    string = new char[len + 1];
102:    int i;
103:    for (i = 0; i < len; i++)
104:        string[i] = rhs[i];
105:    string[len] = '\0';
106:    return *this;
107:   // std::cout << "\tString operator=()\n";
108: }
109: }
110: //non constant offset operator, returns
111: // reference to character so it can be changed
112: char &String::operator[](int offset)
113: {
114: if (offset > len)
115: return string[len - 1];
116: else
117: return string[offset];
118: }
119: 
120: // constant offset operator for use
121: // on const objects (see copy constructor!)
122: char String::operator[](int offset) const
123: {
124: if (offset > len)
125: return string[len - 1];
126: else
127: return string[offset];
128: }
129: 
130: // creates a new string by adding current
131: // string to rhs
132: String String::operator+(const String& rhs)
133: {
134: int totalLen = len + rhs.getLen();
135: String temp(totalLen);
136: int i, j;
137: for (i = 0; i < len; i++)
138: temp[i] = string[i];
139: for (j = 0; j < rhs.getLen(); j++, i++)
140: temp[i] = rhs[j];
141: temp[totalLen] = '\0';
142: return temp;
143: }
144: 
145: // changes current string, returns nothing
146: void String::operator+=(const String& rhs)
147: {
148: int rhsLen = rhs.getLen();
149: int totalLen = len + rhsLen;
150: String temp(totalLen);
151: int i, j;
152: for (i = 0; i < len; i++)
153: temp[i] = string[i];
154: for (j = 0; j < rhs.getLen(); j++, i++)
155: temp[i] = rhs[j];
156: temp[totalLen] = '\0';
157: *this = temp;
158: }
159: 
160: // int String::ConstructorCount = 0;
161: 
162: // std::ostream& operator<<(std::ostream& stream,
163: // String& newString)
164: {
165: stream << newString.getString();
166:     return stream;
167: }
168: 
169: class pAddress
170: {
171: public:
172:     pAddress(SERVICE newService,
173:             const String& newAddress,
174:             const String& newDisplay):
175:         service(newService),
176:         addressString(newAddress),
177:         displayString(newDisplay)
178:     {}
179:     // pAddress(String, String);
180:     // pAddress();
181:     // pAddress(const pAddress&);
182: private:
183:     friend std::ostream& operator<<(
184:         std::ostream& stream, pAddress& address);
185:     String getDisplayString()
186:     { return displayString; }
187: private:
188:     SERVICE service;
189:     String addressString;
190:     String displayString;
191: };
192: std::ostream& operator<<
193: ( std::ostream& stream, pAddress& address)
194: {
195:     stream << address.getDisplayString();
196:     return stream;
197: }
198: 
199: class PostMasterMessage
200: {
201: public:
202:     PostMasterMessage();
203:     PostMasterMessage(const pAddress& newSender,
204:                     const pAddress& newRecipient,
205:                     const String& newSubject,
206:                     const pDate& newCreationDate);
207:     ~PostMasterMessage(){}
208:     void Edit(); // invoke editor on this message
209: 
210:     pAddress& getSender() { return sender; }
211:     pAddress& getRecipient() { return recipient; }
212:     String& getSubject() { return subject; }
213:     void setSender(pAddress& );
214:     // other member accessors
215: 
216:     // operator functions here, including operator equals
217:     // and conversion routines to turn PostMaster messages
218:     // into messages of other formats.
219: 
220: 
221: 
222: 
223: 
224: private:
225:     pAddress sender;
226:     pAddress recipient;
227:     String subject;
228:     pDate creationDate;
229:     pDate lastModDate;
230:     pDate firstReadDate;
231:     pDate firstPrintDate;
232:     pDate lastReadDate;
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
256: int main()
257: {
258:     pAddress sender(
259:         PostMaster, "james@ezemplio.com", "James");
260:     pAddress recipient(
261:         PostMaster, "sharon@ezemplio.com", "Sharon");
262:     PostMasterMessage newMessage(
263:         sender, recipient, "Greetings");
264:     std::cout << "Message review. \n";
265:     std::cout << "From: "<< newMessage.getSender() << " \n";
266:     std::cout << "To: "<< newMessage.getRecipient() << " \n";
267:     std::cout << "Subject: "<< newMessage.getSubject() << " \n";
268:     return 0;
269: }
```

Here's the output:

Postmaster message created.
Message review.
From: James
To: Sharon
Subject: Greetings

On line 4, pDate is type-defined to be an unsigned long. It is not uncommon for dates to be stored as a long integer, typically as the number of seconds since an arbitrary starting date, such as January 1, 1900. In this program, this is a placeholder; you would expect to eventually turn pDate into a real class.

On lines 6-7, an enumerated constant, SERVICE, is defined to enable the address objects to keep track of what type of address they are, including PostMaster, Gmail, and so forth.

Lines 9-167 represent the interface to and implementation of String, along much the same lines as you have seen in previous chapters. The String class is used for a number of member variables in all the message classes and in various other classes used by messages, and as such, it is pivotal in your program. A full and robust String class will be essential to making your message classes complete.

On lines 169-191, the pAddress class is declared. This represents only the fundamental functionality of this class, and you would expect to flesh this out after your program is better understood. These objects represent essential components in every message: both the sender's address and that of the recipient. A fully functional pAddress object will be able to handle forwarding messages, replies, and so forth.

It is the pAddress object's job to keep track of both the display string and the internal routing string for its service. One open question for your design is whether there should be one pAddress object, or whether it should be subclassed for each service type. For now, the service is tracked as an enumerated constant that is a member variable of each pAddress object.

Lines 200-233 show the interface to the PostMasterMessage class. In this particular listing, this class stands on its own, but soon you'll want to make this part of its inheritance hierarchy. When you do redesign this to inherit from Message, some of the member variables might move into the base classes, and some of the member functions might become overrides of base class member functions.

A variety of other constructors, accessors, and other member functions will be required to make this class fully functional. Note that what this listing illustrates is that your class does not have to be 100% complete before you can write a simple driver program to test some of your assumptions.

On lines 251-254, the Edit() function is stubbed out in just enough detail to indicate where the editing functionality will be put after this class is fully operational.

Lines 257-273 represent the driver program. Currently, this program does nothing more than exercise a few of the accessor functions and the operator<< overload.
