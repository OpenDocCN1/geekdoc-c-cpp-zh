```
22     this->side3 = side3;
23     }
24
25     double getSide1() const
26     {
27         return side1;
28     }
29
30     double getSide2() const
31     {
32         return side2;
33     }
34
35     double getSide3() const
36     {
37         return side3;
38     }
39     }
40     void setSide1(double side1)
41     {
42         if (!isValid(side1, side2, side3))
43             throw TriangleException(side1, side2, side3);
44         this->side1 = side1;
45     }
46
47     void setSide2(double side2)
48     {
49         if (!isValid(side1, side2, side3))
50             throw TriangleException(side1, side2, side3);
51
52         this->side2 = side2;
53     }
54
55     void setSide3(double side3)
56     {
57         if (!isValid(side1, side2, side3))
58             throw TriangleException(side1, side2, side3);
59
60         this->side3 = side3;
61     }
62
63     double getPerimeter() const
64     {
65         return side1 + side2 + side3;
66     }
67
68     double getArea() const
69     {
70         double s = getPerimeter() / 2;
71         return sqrt(s * (s - side1) * (s - side2) * (s - side3));
72     }
73
74     private:
75     double side1, side2, side3;
76
77     check sides
78     bool isValid(double side1, double side2, double side3) const
```