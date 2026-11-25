# LISTING 16.6 Continued

```
5: public:
6: void move() const { std::cout << "Mammal moves one step\n"; }
7: void move(int distance) const
8: { std::cout << "Mammal moves " << distance << " steps\n"; }
9: protected:
10: int age;
11: int weight;
12: };
13:
14: class Dog : public Mammal
15: {
16: public:
17: void move() const { std::cout << "Dog moves 5 steps\n"; }
18: }; // you may receive a warning that you are hiding a function!
19:
20: int main()
21: {
22: Mammal bigAnimal;
23: Dog fido;
24: bigAnimal.move();
25: bigAnimal.move(2);
26: fido.move();
27: // fido.move(10);
28: return 0;
29: }
```

The Mammal6 program produces this output when run:

Mammal moves one step
Mammal moves 2 steps
Dog moves 5 steps

All the extra methods and data have been removed from these classes. On lines 6–8, the Mammal class declares the overloaded move() methods. On line 17, Dog overrides the version of move() with no parameters. These are invoked on lines 24–26, and the output reflects this as executed.

Line 27, however, is commented out, as it causes a compile-time error. Although the Dog class could have called the move(int) method if it had not overridden the version of move() without parameters, now that it has done so it must override both to use both. This is reminiscent of the rule that states if you supply any constructor the compiler will no longer supply a default constructor.

It is a common mistake to hide a base class method, when you intend to override it, by forgetting to include the keyword const. That keyword is part of the signature, and leaving it off changes the signature and thus hides the member function instead of overriding it.