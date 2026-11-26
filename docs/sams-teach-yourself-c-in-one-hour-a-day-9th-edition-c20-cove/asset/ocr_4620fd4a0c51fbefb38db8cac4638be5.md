```
36: void Swim()
37: {
38:     cout << "Carp swims real slow" << endl;
39:     Fish::Swim();
40: }
41: };
42: };
43:
44: int main()
45: {
46:     Carp myLunch;
47:     Tuna myDinner;
48:
49:     cout << "Getting my food to swim" << endl;
50:
51:     cout << "Lunch: ";
52:     myLunch.Swim();
53:
54:     cout << "Dinner: ";
55:     myDinner.Fish::Swim();
56:
57:     return 0;
58: }
```

# Output

Getting my food to swim
Lunch: Carp swims real slow
Swims in lake
Dinner: Swims in sea

# Analysis

Carp::Swim() in Lines 37 through 41 demonstrates calling the base class function Fish::Swim() using the scope resolution operator (::). Line 55, on the other hand, shows how you would use the scope resolution operator (::) to invoke the base class method Fish::Swim() from main(), given an instance of the derived class Tuna.

# A Derived Class Hiding the Base Class's Methods

Overriding can take an extreme form where Tuna::Swim() can potentially hide all overloaded versions of Fish::Swim() that are available, even causing compilation failure when the overloaded versions are used; hence, this form is called hidden. See Listing 10.6.

# Input