```
78   }
79   // Restore normal text attribute
80   SetConsoleTextAttribute(outHandle, 7);
81 }
82
83 //***************************************************************
84 // Constructor sets the color, position, and      *
85 // dimensions for a box shape, and draws          *
86 // the box at its initial position                *
87 //***************************************************************
88 Box::Box(int rowPos, int colPos, int width, int height)
89 {
90   setColor(4);
91   setPosition(rowPos, colPos);
92   this->width = width;
93   this->height = height;
94   draw();
95 }
96 //***************************************************************
97 // Constructor sets the color for a Tent shape,   *
98 // sets the position of the tent as well as the   *
99 // length of its base and draws it at its         *
00 // initial position                               *
01 //***************************************************************
02 Tent::Tent(int baseRowPos, int baseColPos, int length)
03 {
04   setColor(2);
05   setPosition(baseRowPos, baseColPos);
06   this->length = length;
07   draw();
08 }
09
10 //***************************************************************
11 // Constructor builds complex shape by assembling a *
12 // vector of constituent shapes                     *
13 //***************************************************************
14 ComplexShape::
15 ComplexShape(const vector<shared_ptr<Shape>>& shapeCollection)
16 {
17   for (int k = 0; k < shapeCollection.size(); k++)
18   {
19     auto p = shapeCollection[k];
20     shapes.push_back(p);
21   }
22 }
23
24 //***************************************************************
25 // Moves a complex shape by moving the            *
26 // constituent shapes                               *
27 //***************************************************************
28 void ComplexShape::move()
29 {
30   for (int k = 0; k < shapes.size(); k++)
31     shapes[k]->move();
32 }
```