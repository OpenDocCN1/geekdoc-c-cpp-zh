
## LISTING 13.2 The Full Text of ConstPasser.cpp

```cpp
1: #include <iostream>
2:
3: class SimpleCat
4: {
5:   public:
6:     SimpleCat();
7:     SimpleCat(SimpleCat&);
8:     ~SimpleCat();
9:
10:    int GetAge() const { return itsAge; }
11:    void SetAge(int age) { itsAge = age; }
12:
13:   private:
14:     int itsAge;
15: };
16:
17: SimpleCat::SimpleCat()
18: {
19:   std::cout << "Simple Cat Constructor ...\n";
20:   itsAge = 1;
21: }
22:
23: SimpleCat::SimpleCat(SimpleCat&)
24: {
25:   std::cout << "Simple Cat Copy Constructor ...\n";
26: }
27:
28: SimpleCat::~SimpleCat()
29: {
30:   std::cout << "Simple Cat Destructor ...\n";
31: }
32:
33: const SimpleCat * const
34: FunctionTwo (const SimpleCat *const theCat);
35:
36: int main()
37: {
38:   std::cout << "Making a cat ...\n";
39:   SimpleCat Frisky;
40:   std::cout << "Frisky is ";
41:   std::cout << Frisky.GetAge() << " years old\n";
42:   int age = 5;
43:   Frisky.SetAge(age);
44:   std::cout << "Frisky is ";
45:   std::cout << Frisky.GetAge() << " years old\n";
46:   std::cout << "Calling FunctionTwo ...\n";
47:   FunctionTwo(&Frisky);
48:   std::cout << "Frisky is ";
49:   std::cout << Frisky.GetAge() << " years old\n";
50:   return 0;
51: }
52: // functionTwo, passes a const pointer
53: const SimpleCat * const
54: FunctionTwo (const SimpleCat * const theCat)
56: {
57:     std::cout << "Function Two. Returning . . .\n";
58:     std::cout << "Frisky is now " << theCat->GetAge();
59:     std::cout << " years old\n";
60:     // theCat->SetAge(8); const!
61:     return theCat;
62: }
```

Here's the output:

```
Making a cat...
Simple Cat Constructor...
Frisky is 1 years old
Frisky is 5 years old
Calling FunctionTwo...
Function Two. Returning...
Frisky is now 5 years old
Frisky is 5 years old
Simple Cat Destructor...
```

SimpleCat has added two accessor functions: GetAge() on line 10, which is a const function; and SetAge() on line 11, which is not. It has also added the member variable itsAge on line 14.

The constructor, copy constructor, and destructor are still defined to display their messages. The copy constructor is never called, however, because the object is passed by reference and no copies are made. On line 39, an object is created, and its default age is printed on lines 40 and 41.

On line 43, itsAge is set using the accessor SetAge(), and the result is displayed on lines 43 and 44. FunctionOne() is not used in this program, but FunctionTwo() is called.

FunctionTwo() has changed slightly; the parameter and return value are now declared, on lines 33 and 34, to take a constant pointer to a constant object and to return a constant pointer to a constant object.

Because the parameter and return value are still passed by reference, no copies are made, and the copy constructor is not called. The pointer in FunctionTwo(), however, is now constant and, therefore, cannot call the non-const member function, SetAge(). If the call to SetAge() on line 60 were not commented out, the program would not compile.

Note that the object created in main() is not constant, and Frisky can call SetAge(). The address of this nonconstant object is passed to FunctionTwo(), but because the FunctionTwo() declaration declares the pointer to be a constant pointer, the object is treated as if it were constant.

## References as an Alternative to Pointers

The ConstPasser program solves the problem of making extra copies, saving the calls to the copy constructor and destructor. It uses constant pointers to constant objects, thereby solving the problem of the called function making impermissible changes to the objects passed as parameters. The method is still somewhat cumbersome, however, because the objects passed to the function are pointers.

Because you know the parameters will never be NULL, it is easier to work with the function if references are passed in rather than pointers. The RefPasser program in Listing 13.3 rewrites the previous project to use references rather than pointers.

## LISTING 13.3 The Full Text of RefPasser.cpp

```cpp
1: #include <iostream>
2:
3: class SimpleCat
4: {
5: public:
6: SimpleCat();
7: SimpleCat(SimpleCat&);
8: ~SimpleCat();
9:
10: int GetAge() const { return itsAge; }
11: void SetAge(int age) { itsAge = age; }
12:
13: private:
14: int itsAge;
15: };
16:
17: SimpleCat::SimpleCat()
18: {
19: std::cout << "Simple Cat Constructor...\n";
20: itsAge = 1;
21: }
22:
23: SimpleCat::SimpleCat(SimpleCat&)
24: {
25: std::cout << "Simple Cat Copy Constructor...\n";
26: }
27:
28: SimpleCat::~SimpleCat()
29: {
30: std::cout << "Simple Cat Destructor...\n";
31: }
32:
33: const SimpleCat & FunctionTwo (const SimpleCat & theCat);
34:
35: int main()
36: {
37: std::cout << "Making a cat...\n";
38: SimpleCat Frisky;
39:     std::cout << "Frisky is " << Frisky.GetAge()
40:          << " years old\n";
41:
42:     int age = 5;
43:     Frisky.SetAge(age);
44:     std::cout << "Frisky is " << Frisky.GetAge()
45:          << " years old\n";
46:
47:     std::cout << "Calling FunctionTwo...\n";
48:     FunctionTwo(Frisky);
49:     std::cout << "Frisky is " << Frisky.GetAge()
50:          << " years old\n";
51:
52:     return 0;
53: }
54: // functionTwo passes a ref to a const object
55: const SimpleCat & FunctionTwo (const SimpleCat & theCat)
56: {
57:     std::cout << "Function Two. Returning...\n";
58:     std::cout << "Frisky is now " << theCat.GetAge()
59:          << " years old\n";
60:     // theCat.SetAge(8); const!
61:     return theCat;
62: }
```

This program has the following output:

```
Making a cat...
Simple Cat Constructor...
Frisky is 1 years old
Frisky is 5 years old
Calling FunctionTwo...
Function Two. Returning...
Frisky is now 5 years old
Frisky is 5 years old
Simple Cat Destructor...
```

The output is identical to that produced by the previous program. The only significant change is that FunctionTwo() now takes and returns a reference to a constant object. Once again, working with references is somewhat simpler than working with pointers, and the same savings and efficiency, and the safety provided by using const, are achieved.

## When to Use References and When to Use Pointers

Generally, C++ programmers strongly prefer references to pointers because they are cleaner and easier to use. References cannot be reassigned, however. If you need to point first to one object and then to another, you must use a pointer. References cannot be NULL, so if there is any chance that the object in question might be, you must use a pointer rather than a reference. If you want to allocate dynamic memory from the heap, you have to use pointers as discussed in previous hours.

## Don't Return a Reference to an Object That Isn't in Scope!

After C++ programmers learn to pass by reference, they have a tendency to go hog-wild. It is possible, however, to overdo it. Remember that a reference always is an alias that refers to some other object. If you pass a reference into or out of a function, be sure to ask yourself, “What is the object I’m aliasing, and will it still exist every time it’s used?”

The ReturnRef program in Listing 13.4 illustrates the danger of returning a reference to an object that no longer exists.

## LISTING 13.4 The Full Text of ReturnRef.cpp

```cpp
1: #include <iostream>
2:
3: class SimpleCat
4: {
5:   public:
6:     SimpleCat(int age, int weight);
7:     ~SimpleCat() {}
8:     int GetAge() { return itsAge; }
9:     int GetWeight() { return itsWeight; }
10:   private:
11:     int itsAge;
12:     int itsWeight;
13: };
14:
15: SimpleCat::SimpleCat(int age, int weight):
16:   itsAge(age), itsWeight(weight) {}
17:
18: SimpleCat &TheFunction();
19:
20: int main()
21: {
22:   SimpleCat &Cat = TheFunction();
23:   int age = Cat.GetAge();
24:   std::cout << "Cat is " << age << " years old!\n";
25:   return 0;
26: }
27:
28: SimpleCat &TheFunction()
29: {
30:   SimpleCat Frisky(5,9);
31:   return Frisky;
32: }
```
