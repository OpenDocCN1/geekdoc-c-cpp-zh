# LISTING 11.1 The Full Text of HeapCreator.cpp

```
1: #include <iostream>
2:
3: class SimpleCat
4: {
5:   public:
6:     SimpleCat();
7:     ~SimpleCat();
8:   private:
9:     int itsAge;
10: };
11:
12: SimpleCat::SimpleCat()
13: {
14:   std::cout << "Constructor called\n";
15:   itsAge = 1;
16: }
17:
18: SimpleCat::~SimpleCat()
19: {
20:   std::cout << "Destructor called\n";
21: }
22:
23: int main()
24: {
25:   std::cout << "SimpleCat Frisky ...\n";
26:   SimpleCat Frisky;
27:
28:   std::cout << "SimpleCat *pRags = new SimpleCat ...\n";
29:   SimpleCat * pRags = new SimpleCat;
30:
31:   std::cout << "delete pRags ...\n";
32:   delete pRags;
33:
34:   std::cout << "Exiting, watch Frisky go ...\n";
35:   return 0;
36: }
```

The program displays the following output:

```
SimpleCat Frisky ...
Constructor called
SimpleCat *pRags = new SimpleCat ...
Constructor called
delete pRags ...
Destructor called
Destructor called
Exiting, watch Frisky go ...
Destructor called
```