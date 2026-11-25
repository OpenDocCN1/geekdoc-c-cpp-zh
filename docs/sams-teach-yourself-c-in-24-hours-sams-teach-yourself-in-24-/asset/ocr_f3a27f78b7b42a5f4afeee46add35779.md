# LISTING 11.2 Continued

```
23:     delete Frisky;
24:     return 0;
25: }
26: 
```

HeapAccessor produces this output:

Frisky is 2 years old
Frisky is 5 years old

On line 16, a SimpleCat object is instantiated on the heap. The default constructor sets its age to 2, and the GetAge() member function is called on line 17. Because this is a pointer, the points-to operator -> is used to access the member data and functions. On line 20, the SetAge() function is called, and GetAge() is accessed again on line 21.

# Member Data on the Heap

One or more of the data members of a class can be a pointer to an object on the heap. The memory can be allocated in the class constructor or in one of its functions, and it can be deleted in its destructor, as the DataMember program in Listing 11.3 illustrates.

# LISTING 11.3 The Full Text of DataMember.cpp

```
1: #include <iostream>
2:
3: class SimpleCat
4: {
5:   public:
6:     SimpleCat();
7:     ~SimpleCat();
8:     int GetAge() const { return *itsAge; }
9:     void SetAge(int age) { *itsAge = age; }
10:
11:     int GetWeight() const { return *itsWeight; }
12:     void setWeight(int weight) { *itsWeight = weight; }
13:
14:   private:
15:     int *itsAge;
16:     int *itsWeight;
17: };
18:
19: SimpleCat::SimpleCat()
20: {
21:     itsAge = new int(2);
22:     itsWeight = new int(5);
23: }
24:
25: SimpleCat::~SimpleCat()
```