
Of course, in order to set the line number properly, you need to modify your readIntegerFile() function to track the number of lines read instead of just reading integers directly. Here is a new readIntegerFile() function that uses the new exceptions:

```cpp
void readIntegerFile(const string& FileName, vector<int>& dest)
    throw(FileOpenError, FileReadError)
{
    ifstream istr;
    int temp;
    string line;
    int lineNumber = 0;
    istr.open(FileName.c_str());
    if (istr.fail()) {
        // We failed to open the file: throw an exception.
        throw FileOpenError(FileName);
    }

    while (istr.eof()) {
        // Read one line from the file.
        getline(istr, line);
        lineNumber++;
        // Create a string stream out of the line.
        istringstream lineStream(line);
        // Read the integers one by one and add them to the vector.
        while (lineStream >> temp) {
            dest.push_back(temp);
        }
        if (!lineStream.eof()) {
            // Some other error. Close the file and throw an exception.
            istr.close();
            throw FileReadError(fileName, lineNumber);
        }
    }
    istr.close();
}
```

Code snippet from ExceptionsAndPolymorphism\WritingExceptions.cpp

Now, code that calls readIntegerFile() can use polymorphism to catch exceptions of type FileError like this:

```cpp
try {
    readIntegerFile(fileName, myInts);
} catch (const FileError& e) {
    cerr << e.what() << endl;
}
return 1;
```

Code snippet from ExceptionsAndPolymorphism\WritingExceptions.cpp

There is one trick to writing classes whose objects will be used as exceptions. When a piece of code throws an exception, the object or value thrown is copied. That is, a new object is constructed from the old object by using the copy constructor. It must be copied because the original could go out of scope (and be destroyed and have its memory reclaimed) before the exception is caught, higher up in the stack. Thus, if you write a class whose objects will be thrown as exceptions, you must make those objects copyable. This means that if you have dynamically allocated memory, you must write a destructor, copy constructor, and assignment operator, as described in Chapter 7.

> Objects thrown as exceptions are always copied by value at least once.

> Catch exception objects by reference to avoid unnecessary copying.

## C++11 Nested Exceptions

It could happen that during handling of a first exception, a second exceptional situation is triggered which requires a second exception to be thrown. Unfortunately, when you throw the second exception, all information about the first exception that you are currently trying to handle will be lost. C++11 provides a solution to this problem with the concept of *nested exceptions*, which allow you to nest a caught exception in the context of a new exception. To that end, a mix-in class called `std::nested_exception` is provided which captures and stores a copy of the exception currently being processed. A catch handler for the second exception can use a `dynamic_cast` to get access to the `nested_exception` representing the first exception. The following example will demonstrate the use of nested exceptions. The first thing you need to do is to define your own exception class and at least inherit from the `nested_exception` mix-in class. This example defines a `MyException` class which derives from `exception` and from the mix-in class `nested_exception`. It also accepts a string in its constructor.

```cpp
class MyException : public std::exception, public std::nested_exception
{
public:
    MyException(const char* msg) : msg(msg) {}
    virtual ~MyException() noexcept {}
    virtual const char* what() const noexcept { return msg.c_str(); }
protected:
    std::string msg;
};
```

Code snippet from NestedException\NestedException.cpp

When you are handling a first exception and you need to throw a second exception with the first one nested inside it, you need to use the `std::throw_with_nested()` function. This function requires as parameter an instance of a class that inherits from nested_exception, like the MyException class in this example. The following doSomething() function throws a runtime_error which is immediately caught in the catch handler. The catch handler writes a message and then uses the throw_with_nested() function to throw a second exception that has the first one nested inside it. Note that nesting the exception inside the MyException instance happens automatically due to the nested_exception mix-in class.

![](img/54b594caaf7430c479dc1b5dd490a4e6_374_0.png)

```cpp
void doSomething()
{
 try
 {
 throw std::runtime_error("Throwing a runtime_error exception");
 }
 catch (const std::runtime_error& e)
 {
 std::cout << __func__ << " caught a runtime_error" << std::endl;
 std::cout << __func__ << " throwing MyException" << std::endl;
 std::throw_with_nested(
 MyException("MyException with nested runtime_error"));
 }
}
```

Code snippet from NestedException/NestedException.cpp

The following main() function demonstrates how to handle the exception with a nested exception. The code calls the doSomething() function and has one catch handler for exceptions of type MyException. When it catches such an exception, it writes a message and then uses a dynamic_cast to get access to the nested exception. If there is no nested exception inside, the result will be a null pointer. If there is a nested exception inside, the rethrow_nested() method on the nested_exception is called. This will cause the nested exception to be rethrown which you can then catch in another try/catch block.

![](img/54b594caaf7430c479dc1b5dd490a4e6_374_1.png)

```cpp
int main()
{
 try
 {
 doSomething();
 }
 catch (const MyException& e)
 {
 std::cout << __func__ << " caught MyException: " << e.what()
 << std::endl;
 const std::nested_exception* pNested =
 dynamic_cast<const std::nested_exception*>(&e);
 if (pNested)
 {
 try
 {
 pNested->rethrow_nested();
 }
 catch (const std::runtime_error& e)
 {
 // Handle nested exception
 std::cout << " Nested exception: " << e.what()
 << std::endl;
 }
 }
 }
 return 0;
}
```

Code snippet from NestedException/NestedException.cpp

The output should be as follows:

```
doSomething caught a runtime_error
doSomething throwing MyException
main caught MyException: MyException with nested runtime_error
  Nested exception: Throwing a runtime_error exception
```

The preceding main() function uses a dynamic_cast to check for the nested exception. Since you always have to perform this dynamic_cast if you want to check for a nested exception, the standard provides a small wrapper called std::rethrow_if_nested() that does it for you. This wrapper can be used as follows:

```cpp
int main()
{
    try
    {
        doSomething();
    } catch (const MyException& e) {
        std::cout << __func__ << " caught MyException: " << e.what()
            << std::endl;
        try {
            std::rethrow_if_nested(e);
        } catch (const std::runtime_error& e) {
            // handle nested exception
            std::cout << " Nested exception: " << e.what() << std::endl;
        }
    }
    return 0;
}
```

Code snippet from NestedException/NestedException.cpp

## STACK UNWINDING AND CLEANUP

When a piece of code throws an exception, it searches for a catch handler on the stack. This catch handler could be zero or more function calls up the stack of execution. When one is found, the stack is stripped back to the stack level that defines the catch handler by unwinding all intermediate stack frames. Stack unwinding means that the destructors for all locally-scoped names are called and all code remaining in each function past the current point of execution is skipped.

However, in stack unwinding, pointer variables are not freed, and other cleanup is not performed. This behavior can present problems, as the following code demonstrates:

```cpp
void funcOne() throw(exception);
void funcTwo() throw(exception);
int main()
{
    try {
        funcOne();
    } catch (const exception& e) {
```
