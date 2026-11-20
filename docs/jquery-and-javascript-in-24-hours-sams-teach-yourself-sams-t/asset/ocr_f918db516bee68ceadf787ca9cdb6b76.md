```
47: void Rectangle::draw()
48: {
49:     for (int i = 0; i < length; i++)
50:     {
51:         for (int j = 0; j < width; j++)
52:             std::cout << "* ";
53:
54:         std::cout << "\n";
55:     }
56: }
57:
58: class Square : public Rectangle
59: {
60: public:
61:     Square(int len);
62:     Square(int len, int width);
63:     ~Square() {}
64:     long getPerim() { return 4 * getLength(); }
65: };
66:
67: Square::Square(int newLen) :
68:     Rectangle(newLen, newLen)
69: {}
70:
71: Square::Square(int newLen, int newWidth) :
72:     Rectangle(newLen, newWidth)
73: {
74:     if (getLength() != getWidth())
75:         std::cout << "Error, not a square ... a rectangle?\n";
76: }
77:
78: int main()
79: {
80:     int choice;
81:     bool fquit = false;
82:     Shape * sp;
83:
84:     while (1)
85:     {
86:         std::cout << "(1) Circle (2) Rectangle (3) Square (0) Quit: ";
87:         std::cin >> choice;
88:
89:         switch (choice)
90:         {
91:             case 1:
92:                 sp = new Circle(5);
93:                 break;
94:             case 2:
```