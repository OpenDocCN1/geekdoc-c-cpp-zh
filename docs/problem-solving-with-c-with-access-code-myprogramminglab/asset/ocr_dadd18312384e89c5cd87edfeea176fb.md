```
using namespace std;
class PartFilledArray
{
public:
PartFilledArray(int array_size);
PartFilledArray(const PartFilledArray& object);
~PartFilledArray();
void operator=(const PartFilledArray& right_side);
void add_value(double new_entry);
// There would probably be more member functions
// but they are irrelevant to this exercise.
protected:
double *a;
int max_number;
int number_used;
};
PartFilledArray::PartFilledArray(int array_size)
: max_number(array_size), number_used(0)
{
a = new double[max_number];
}
```

(Many authorities would say that the member variables should be private rather than protected. We tend to agree. However, using protected makes for a better practice assignment, and you should have some experience with protected variables because some programmers do use them.)

+   10. Define a class called PartFilledArray\Max that is a derived class of the class PartFilledArray. The class PartFilledArray\Max has one additional member variable named max_value that holds the maximum value stored in the array. Define a member accessor function named get_max that returns the maximum value stored in the array. Redefine the member function add_value and define two constructors, one of which has an int argument for the maximum number of entries in the array. Also define a copy constructor, an overloaded assignment operator, and a destructor. (A real class would have more member functions, but these will do for an exercise.)

# 15.3 POLYMORPHISM

> I did it my way.
> FRANK SINATRA

Polymorphism refers to the ability to associate multiple meanings to one function name. As it has come to be used today, polymorphism refers to a very particular way of associating multiple meanings to a single function