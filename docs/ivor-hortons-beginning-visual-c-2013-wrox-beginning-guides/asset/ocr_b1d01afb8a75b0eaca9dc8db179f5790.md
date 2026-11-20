```
std::cout << "\nEnter non-zero float values separated by spaces(some negative)."
          << "Enter 0 to end." << std::endl;
loadList << values;
std::cout << "The list contains: " << std::endl;
listAll(values);
values.remove_if(is_negative<double>());
std::cout << "\nAfter applying remove_if() the list contains: " << std::endl;
listAll(values);
}
```

Here's some sample output from this program:

```
Enter non-zero integers separated by spaces. Enter 0 to end.
23 -4 -5 66 67 89 -1 22 34 -34 78 62 -9 99 -19 0
The list contains:
23 -4 -5 66 67 89 -1 22 34 -34 78 62 -9 99 -19
After applying remove_if() the list contains:
23 66 67 89 22 34 78 62 99

Enter non-zero float values separated by spaces(some negative!).Enter 0 to end.
2.5 -3.1 5.5 100 -99 -0.075 1.075 13 -12.1 13.2 0
The list contains:
2.5 -3.1 5.5 100 -99 -0.075 1.075 13 -12.1 13.2
After applying remove_if() the list contains:
2.5 5.5 100 1.075 13 13.2
```

# How It Works

The output shows that the predicate works for int and double values. The remove_if() function applies the predicate to each element in a list and deletes the elements for which the predicate returns true.

The body of the loadList<T>() template function that reads the input is:

```
T value;
while(std::cin >> value , value != T())) //Read non-zero values
    data.emplace_back(std::move(value));
```

The local variable value is defined as type T, the type parameter for the template, so this will be of whatever type you use to instantiate the function. The input is read in the while loop, and values continue to be read until you enter zero, in which case the last expression in the while loop condition will be false, thus ending the loop. Using emplace_back() with an rvalue reference to value moves value to the list, rather than copying it.

The body of the allList<T>() function template is essentially the same as the function with the same name in the previous example. Note how you can use auto, even in a template. This deduces the type for the for loop control variable, t, which maps to the type required for the elements in the list container that is passed as the argument. If you wanted to try out the merge() function within this example, you could add the following code before the return statement in main():

```
// Another list to use in merge
std::list<double> morevalues;
std::cout << "\nEnter non-zero float values separated by spaces. Enter 0 to end."
          << std::endl;
loadlist(morevalues);
std::cout << "The list contains: " << std::endl;
listAll(morevalues);
```