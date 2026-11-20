This calls the Mammal member function explicitly. This hour's final project, the Mammal7 program in Listing 16.7, illustrates this idea.

# LISTING 16.7 The Full Text of Mammal7.cpp

```
1: #include <iostream>
2:
3: class Mammal
4: {
5: public:
6:   void move() const { std::cout << "Mammal moves one step\n"; }
7:   void move(int distance) const
8:   {
9:     std::cout << "Mammal moves " << distance << " steps\n";
10: }
11: protected:
12:   int age;
13:   int weight;
14: };
15: class Dog : public Mammal
16: {
17: public:
18:   void move() const;
19: };
20:
21: void Dog::move() const
22: {
23:   std::cout << "Dog moves ...\n";
24:   Mammal::move(3);
25: }
26:
27: int main()
28: {
29:   Mammal bigAnimal;
30:   Dog fido;
31:   bigAnimal.move(2);
32:   fido.Mammal::move(6);
33:   return 0;
34: }
```

Mammal7 produces this output when run:

Mammal moves 2 steps
Mammal moves 6 steps

On line 28, a Mammal object is created, and on line 29, a Dog object is created. The member function call on line 30 invokes the move() function of Mammal, which takes an integer.