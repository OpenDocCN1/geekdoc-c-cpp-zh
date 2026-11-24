16.2.3 An algorithm in which the actions or steps are defined but the data types of the items being manipulated are not. 16.2.4 The use of the same name for different functions, distinguished from each other by their parameter lists. 16.2.5 It allows functions that perform the same action on different parameter types to have the same name. 16.2.6 Function overloading can be improved by using a function template. 16.3.1 bool operator (some class)

16.3.2 It can lead to algorithms that are specified in a natural and compact syntax for a particular context (e.g., matrix multiplication). 16.3.3 Overuse of operator overloading can lead to confusing code where it appears that exceptions are manipulating built-in types when they are actually operating on user-defined types. 16.4.1 An unusual, often unpredictable event that requires special processing.

16.4.2 class BadData
{}

```
void getAge() // Don't forget the semicolon
b. void getAge() int&& age )
{
    cout << "Enter your age: ";
    cin >> age;
    if (age < 0)
        throw BadData();
}
```

16.4.3 try

```
{
    GetAge(age);
}
catch ( BadData )
{
    cout << "Age must not be negative." << endl;
}
throw;
}
```

16.4.4 When an argument is unpredictable. 16.4.5 An exception handler is a section of program code that is executed when a particular exception occurs. 16.4.6 The throw statement. 16.4.7 The formal parameter is the exact type of an exception that was thrown and is used to determine which exception handler to execute.

# Exam Preparation Exercises

+   1. In C++, two (nontemplate) functions can have the same name. True or false?

+   2. In C++, two (nontemplate) classes can have the same name. True or false?

+   3. Is the following a function template, a template function, or neither?

```
template<class T>
T Oneless(T var)
{
    return var-1;
}
```

+   4. In the statement
+   Group<char> oneGroup;

+   a. Is Group<char> a class template, a template class, or neither?
+   b. Is oneGroup a class template, a template class, or neither?

+   5. Define the following terms:

+   a. instantiate (a template)
+   b. specialization (of a template)
+   c. template parameter
+   d. user-defined specialization (of a template)
+   e. template argument