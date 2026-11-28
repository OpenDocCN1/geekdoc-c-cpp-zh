# Program 10-17 (continued)

```
5 using namespace std;
6
7 // Person class
8 class Person
9 {
10 private:
11 string name;
12 int age;
13 public:
14 Person(string namel, int age1)
15 {
16 name = namel;
17 age = age1;
18 }
19 int getAge() { return age; }
20 string getName() { return name; }
21 };
22
23 // Rectangle structure
24 struct Rectangle
25 {
26 int width, height;
27 };
28
29 // Prototypes
30 void magnify(Rectangle *pRect, int mfactor);
31 int lengthOfName(Person *p);
32 void output(Rectangle *pRect);
33
34 int main()
35 {
36 // Create, then magnify a Rectangle by a factor of 3
37 Rectangle rect;
38 rect.width = 4;
39 rect.height = 2;
40 cout << "Initial size of rectangle is ";
41 output(&rect);
42 magnify(&rect, 3);
43 cout << "Size of Rectangle after magnification is ";
44 output(&rect);
45
46 // Create a Person and find the length of the person's name
47 Person *pPerson = new Person("Susan Wu", 32);
48 cout << "The name " << pPerson->getName()
49 << " has length " << lengthOfName(pPerson) << endl;
50
51 return 0;
52 }
53
54 //****************************************************************
55 // Output the dimensions of a rectangle *
56 //****************************************************************
```