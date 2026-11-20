```
27:
28: class Dog : public Mammal
29: {
30: public:
31: // constructors
32: Dog();
33: Dog(int age);
34: Dog(int age, int weight);
35: Dog(int age, BREED breed);
36: Dog(int age, int weight, BREED breed);
37: ~Dog();
38:
39: // accessors
40: BREED getBreed() const { return breed; }
41: void setBreed(BREED newBreed) { breed = newBreed; }
42:
43: // other member functions
44: void wagTail() { std::cout << "Tail wagging ...\n"; }
45: void begForFood() { std::cout << "Begging for food ...\n"; }
46:
47: private:
48: BREED breed;
49: };
50:
51: Mammal::Mammal() :
52: age(1),
53: weight(5)
54: {
55: std::cout << "Mammal constructor ...\n";
56: }
57:
58: Mammal::Mammal(int age) :
59: age(age),
60: weight(5)
61: {
62: std::cout << "Mammal(int) constructor ...\n";
63: }
64:
65: Mammal::~Mammal()
66: {
67: std::cout << "Mammal destructor ...\n";
68: }
69:
70: Dog::Dog() :
71: Mammal(),
72: breed(YORKIE)
73: {
74: std::cout << "Dog constructor ...\n";
```