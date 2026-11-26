```
5: {
6: private:
7:     friend void DisplayAge(const Human& person);
8:     string name;
9:     int age;
10:
11: public:
12:     Human(string humansName, int humansAge)
13:     {
14:         name = humansName;
15:         age = humansAge;
16:     }
17: };
18:
19: void DisplayAge(const Human& person)
20: {
21:     cout << person.age << endl;
22: }
23:
24: int main()
25: {
26:     Human firstMan("Adam", 25);
27:     cout << "Accessing private member age via friend function: ";
28:     DisplayAge(firstMan);
29:
30:     return 0;
31: }
```

# Output

Accessing private member age via friend function: 25

# Analysis

Line 7 contains a declaration that indicates to the compiler that the function `DisplayAge()` in the global scope is a `friend` and therefore is permitted special access to the private members of the class `Human`. You can comment out Line 7 to see a compile failure at Line 21. Like functions, external classes can also be designated as trusted friends, as Listing 9.15 demonstrates.

# Input

Listing 9.15 Using the `friend` Keyword to Allow an External Class `utility` Access to Private Data Members

```
0: #include <iostream>
```