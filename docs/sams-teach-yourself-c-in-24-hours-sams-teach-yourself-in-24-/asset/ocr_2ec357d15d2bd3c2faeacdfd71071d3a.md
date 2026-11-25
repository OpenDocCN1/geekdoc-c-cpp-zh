```
80: {
81:     delete [] value;
82:     len = 0;
83:     // std::cout << "\tString destructor\n";
84: }
85:
86: // operator equals, frees existing memory
87: // then copies string and size
88: String& String::operator=(const String& rhs)
89: {
90:     if (this == &rhs)
91:         return *this;
92:
93:     delete [] value;
94:     value = new char[len + 1];
95:     int i;
96:     for (i = 0; i < len; i++)
97:         value[i] = rhs[i];
98:     value[len] = '\0';
99:     return *this;
100: // std::cout << "\tString operator=\n";
101: }
102:
103: // non constant offset operator, returns
104: // reference to character so it can be
105: // changed!
106: char& String::operator[](int offset)
107: {
108:     if (offset > len)
109:         return value[len - 1];
110:     else
111:         return value[offset];
112: }
113:
114: // constant offset operator for use
115: // on const objects (see copy constructor!)
116: char String::operator[](int offset) const
117: {
118:     if (offset > len)
119:         return value[len-1];
120:     else
121:         return value[offset];
122: }
123:
124: // creates a new string by adding current
125: // string to rhs
126: String String::operator+(const String& rhs)
127: {
128:     int totalLen = len + rhs.getLen();
129:     int i, j;
130:     char *temp = new char[totalLen];
131:     for (i = 0; i < len; i++)
132:         temp[i] = value[i];
133:     for (j = 0; j < rhs.getLen(); j++, i++)
134:         temp[i] = rhs[j];
135:     temp[totalLen] = '\0';
136:     return temp;
137: }
```