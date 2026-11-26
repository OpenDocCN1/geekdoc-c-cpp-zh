```
```cpp
18: {
19:     protected:
20:         FishDummyMember dummy;
21:     public:
22:         // Fish constructor
23:         Fish()
24:         {
25:             cout << "Fish constructor" << endl;
26:         }
27:         ~Fish()
28:         {
29:             cout << "Fish destructor" << endl;
30:         }
31:     };
32:     class TunaDummyMember
33:     {
34:     public:
35:         TunaDummyMember()
36:         {
37:             cout << "TunaDummyMember constructor" << endl;
38:         }
39:         ~TunaDummyMember()
40:         {
41:             cout << "TunaDummyMember destructor" << endl;
42:         }
43:     };
44:     class Tuna: public Fish
45:     {
46:     private:
47:         TunaDummyMember dummy;
48:     public:
49:         Tuna()
50:         {
51:             cout << "Tuna constructor" << endl;
52:         }
53:         ~Tuna()
54:         {
55:             cout << "Tuna destructor" << endl;
56:         }
57:     };
```
```