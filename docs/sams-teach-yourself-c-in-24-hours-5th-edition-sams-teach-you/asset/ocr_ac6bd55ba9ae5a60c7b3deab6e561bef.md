# LISTING 22.3 Continued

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
107:   // std::cout << "\tString operator=(n";
```