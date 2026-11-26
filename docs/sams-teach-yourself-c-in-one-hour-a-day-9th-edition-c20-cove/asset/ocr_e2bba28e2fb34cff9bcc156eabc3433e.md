# Output

About my food
Lunch: Carp swims real slow
Dinner: Tuna swims real fast

# Analysis

The output demonstrates that myLunch.Swim() in Line 51 invokes Carp::Swim(), defined in Lines 37 through 40. Similarly, myDinner.Swim() in Line 54 invokes Tuna::Swim(), defined in Lines 26 through 29. In other words, the implementation of fish::Swim(), in the base class Fish, as shown in Lines 12 through 18, is overridden by the identical function Swim(), which is defined by the classes Tuna and Carp that derive from Fish. The only way to invoke Fish::Swim() is by having main() use the scope resolution operator (::) in explicitly invoking Fish::Swim(), as shown later in this lesson.

# Invoking Overridden Methods of a Base Class

In Listing 10.4, you saw an example of the derived class Tuna overriding the Swim() function in Fish by implementing its version of the function. Essentially:

```
Tuna myDinner;
myDinner.Swim(); // will invoke Tuna::Swim()
```

If you want to invoke Fish::Swim() in Listing 10.4 via main(), you need to use the scope resolution operator (::) in the following way:

```
myDinner.Fish::Swim(); // invokes Fish::Swim() using instance of Tuna
```

Listing 10.5 that follows shortly demonstrates the process of invoking a base class member using an instance of a derived class.

# Invoking Methods of a Base Class in a Derived Class

Typically, Fish::Swim() would contain a generic implementation of swimming that is applicable to all fish—tuna and carp included. If your specialized implementations in Tuna::Swim() and Carp::Swim() need to reuse the base class's generic implementation of Fish::Swim(), you use the scope resolution operator (::), as shown in the following code:

```
class Carp: public Fish
{
public:
Carp(): Fish(true) {}

void Swim()
{
cout << "Carp swims real slow" << endl;
Fish::Swim(); // invoke base class function using operator::
```