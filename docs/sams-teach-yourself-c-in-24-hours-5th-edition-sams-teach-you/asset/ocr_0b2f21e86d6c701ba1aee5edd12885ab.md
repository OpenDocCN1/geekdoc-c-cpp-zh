use a pointer rather than a reference. If you want to allocate dynamic memory from the heap, you have to use pointers as discussed in previous hours.

# # Don't Return a Reference to an Object That Isn't in Scope!

After C++ programmers learn to pass by reference, they have a tendency to go hog-wild. It is possible, however, to overdo it. Remember that a reference always is an alias that refers to some other object. If you pass a reference into or out of a function, be sure to ask yourself, “What is the object I’m aliasing, and will it still exist every time it’s used?”

The ReturnRef program in Listing 13.4 illustrates the danger of returning a reference to an object that no longer exists.

# LISTING 13.4 The Full Text of ReturnRef.cpp

```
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
24:   std::cout << "rCat is " << age << " years old!\n";
25:   return 0;
26: }
27:
28: SimpleCat &TheFunction()
29: {
30:   SimpleCat Frisky(5,9);
31:   return Frisky;
32: }
```