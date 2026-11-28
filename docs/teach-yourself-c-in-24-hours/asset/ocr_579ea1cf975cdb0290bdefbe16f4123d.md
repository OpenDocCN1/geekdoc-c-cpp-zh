```
24:     int& operator[](int offSet);
25:     const int& operator[](int offSet) const;
26:
27:     // accessors
28:     int getSize() const { return size; }
29:
30:     // friend function
31:     friend std::ostream& operator<<(std::ostream&, const Array&);
32:
33:     private:
34:     int *pType;
35:     int size;
36:     };
37:
38:     Array::Array(int newSize):
39:     size(newSize)
40:     {
41:     pType = new int[size];
42:     for (int i = 0; i < size; i++)
43:     pType[i] = 0;
44:     }
45:
46:     Array& Array::operator=(const Array &rhs)
47:     {
48:     if (this == &rhs)
49:     return *this;
50:     delete [] pType;
51:     size = rhs.getSize();
52:     pType = new int[size];
53:     for (int i = 0; i < size; i++)
54:     pType[i] = rhs[i];
55:     return *this;
56:     }
57:
58:     Array::Array(const Array &rhs)
59:     {
60:     size = rhs.getSize();
61:     pType = new int[size];
62:     for (int i = 0; i < size; i++)
63:     pType[i] = rhs[i];
64:     }
65:
66:     int& Array::operator[](int offSet)
67:     {
68:     int size = getSize();
69:     if (offSet >= 0 && offSet < size)
70:     return pType[offSet];
71:     throw XBoundary();
72:     return pType[offSet];
73:     }
74:
75:     const int& Array::operator[](int offSet) const
76:     {
77:     int size = getSize();
78:     if (offSet >= 0 && offSet < size)
79:     return pType[offSet];
80:     throw XBoundary();
81:     return pType[offSet];
```