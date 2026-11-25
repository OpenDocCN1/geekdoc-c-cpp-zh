```
63:         Shape::draw();
64:     }
65:
66:     class Square : public Rectangle
67:     {
68:         public:
69:             Square(int len);
70:             Square(int len, int width);
71:             ~Square() { }
72:             long getPerim() { return 4 * getLength();}
73:         };
74:
75:         Square::Square(int newLen):
76:             Rectangle(newLen, newLen)
77:         { }
78:
79:         Square::Square(int newLen, int newWidth):
80:             Rectangle(newLen, newWidth)
81:         {
82:             if (getLength() != getWidth())
83:                 std::cout << "\nError, not a square ... a rectangle?\n";
84:         }
85:
86:         int main()
87:         {
88:             int choice;
89:             bool fQuit = false;
90:             Shape * sp;
91:
92:             while (1)
93:             {
94:                 std::cout << "(1) Circle (2) Rectangle (3) Square (@) Quit : ";
95:                 std::cin >> choice;
96:
97:                 switch (choice)
98:                 {
99:                     case 1:
100:                       sp = new Circle(5);
101:                       break;
102:                   case 2:
103:                       sp = new Rectangle(4, 6);
104:                       break;
105:                   case 3:
106:                       sp = new Square(5);
107:                       break;
108:                   default:
109:                       fQuit = true;
110:                       break;
111:               }
112:
113:               if (fQuit)
114:                   break;
115:               sp->draw();
116:               std::cout << "\n";
117:           }
118:           return 0;

```