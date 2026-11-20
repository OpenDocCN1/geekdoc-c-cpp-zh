On line 41, the Mammal object calls its speak() function. On line 42, the Dog object calls its speak() function. The output reflects that the correct functions were called. Finally, the two objects go out of scope and their destructors are called.

# Overloading Versus Overriding

The terms overloading and overriding sound similar and do similar things in C++. When you overload a member function, you create more than one function with the same name but with different signatures. When you override a member function, you create a function in a derived class with the same name as a function in the base class and with the same signature.

# Hiding the Base Class Member Function

In the Mammal5 program you just created, the Dog class's member function speak() hides the base class's function. This is just what is wanted, but it can have unexpected results. If Mammal has a move() member function that is overloaded, and Dog overrides that function, the Dog function hides all the Mammal functions with that name.

If Mammal overloads move() as three functions—one that takes no parameters, one that takes an integer, and one that takes an integer and a direction—and Dog overrides just the move() function which takes no parameters, it will not be easy to access the other two functions using a Dog object. The Mammal6 program in Listing 16.6 illustrates this problem.

# LISTING 16.6 The Full Text of Mammal6.cpp

```
1: #include <iostream>
2:
3: class Mammal
4: {
5:   public:
6:     void move() const { std::cout << "Mammal moves one step\n"; }
7:     void move(int distance) const
8:     {
9:       ( std::cout << "Mammal moves " << distance << " steps\n";
10:   protected:
11:     int age;
12:     int weight;
13: };
14:
15: class Dog : public Mammal
16: {
17:   public:
18:     void move() const { std::cout << "Dog moves 5 steps\n"; }
19:   }; // you may receive a warning that you are hiding a function!
20: int main()
21: {
```