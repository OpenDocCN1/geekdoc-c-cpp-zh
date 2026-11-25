# LISTING 18.1 Continued

```
15: public:
16:   Cat() { std::cout << "Cat constructor ...\n"; }
17:  ~Cat() { std::cout << "Cat destructor ...\n"; }
18:  void speak() const { std::cout << "Meow!\n"; }
19: };
20:
21: int main()
22: {
23:   Mammal *pCat = new Cat;
24:   pCat->speak();
25:   return 0;
26: }
```

When you run the Mammal12 program, the following output displays:

```
Mammal constructor ...
Cat constructor ...
Meow!
```

On line 8, speak() is declared to be a virtual member function; it is overridden on line 18 and invoked on line 24. Note, again, that pCat is declared to be a pointer to Mammal, but the address of a Cat is assigned to it. As discussed in Hour 17, "Using Polymorphism and Derived Classes," this is the essence of polymorphism.

What happens, however, if you want to add a member function to Cat that is inappropriate for Mammal? Suppose you want to add a function called purr(). Cats purr, but other mammals do not. You would declare your class like this:

```
class Cat: public Mammal
{
public:
   Cat() { std::cout << "Cat constructor ...\n"; }
   ~Cat() { std::cout << "Cat destructor ...\n"; }
   void speak() const { std::cout << "Meow!\n"; }
   void purr() const { std::cout << "Prrrrrrrr!\n"; }
};
```

The problem is this: If you now call purr() using your pointer to Mammal, you get a compiler error stating that "purr is not a member of Mammal."

When your compiler tries to resolve purr() in its Mammal virtual table, there is no entry. You can percolate this function up into the base class, but that is a bad idea. Although it works as an expedient, populating your base class with functions that are specific to derived classes is poor programming practice and a recipe for difficult-to-maintain code.

In fact, this entire problem is a reflection of bad design. Generally, if you have a pointer to a base class that is assigned to a derived class object, it is because you intend to use that object polymorphically, and in this case, you ought not even try to access functions that are specific to the derived class.