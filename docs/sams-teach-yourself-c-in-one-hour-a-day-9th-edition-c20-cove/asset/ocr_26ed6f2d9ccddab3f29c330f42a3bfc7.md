Smart pointers are discussed in detail in Lesson 26, “Understanding Smart Pointers.” This lesson takes a brief look at how overloading operators helps in making smart pointers work.

Analyze the use of `std::unique_ptr` in Listing 12.3 and observe how it uses the operators `*` and `->` to help you use the smart pointer class as you would any normal pointer.

# Input

# Listing 12.3 Using the Smart Pointer `unique_ptr` to Manage a Dynamically Allocated Instance of `Date` Class

```
0: #include <iostream>
1: #include <memory> // new include to use unique_ptr
2: using namespace std;
3:
4: class Date
5: {
6: private:
7:     int day, month, year;
8:     string dateInString;
9:
10: public:
11:     Date(int inMonth, int inDay, int inYear)
12:     : month(inMonth), day(inDay), year(inYear) {};
13:
14:     void DisplayDate()
15:     {
16:         cout << month << " / " << day << " / " << year << endl;
17:     }
18: };
19:
20: int main()
21: {
22:     unique_ptr<int> smartIntPtr(new int);
23:     *smartIntPtr = 42;
24:
25:     // Use smart pointer type like an int*
26:     cout << "Integer value is: " << *smartIntPtr << endl;
27:
28:     unique_ptr<Date> smartHoliday(new Date(12, 25, 2021));
29:     cout << "The new instance date contains: ";
30:
31:     // use smartHoliday just as you would a Date*
32:     smartHoliday->DisplayDate();
33:
34:     return 0; // smart pointers do the deallocation for you
35: }
```