The simplest example to demonstrate exception handling is avoiding division-by-zero. This example throws an exception of type std::invalid_argument, which requires the <stdexcept> header:

```
double SafeDivide(double num, double den)
{
    if (den == 0)
        throw invalid_argument("Divide by zero");
    return num / den;
}

int main()
{
    try {
        cout << SafeDivide(5, 2) << endl;
        cout << SafeDivide(10, 0) << endl;
        cout << SafeDivide(3, 3) << endl;
    } catch (const invalid_argument& e) {
        cout << "Caught exception: " << e.what() << endl;
    }

    return 0;
}
```

The output is as follows:

```
2.5
Caught exception: Divide by zero
```

throw is a keyword in C++, and is the only way to throw an exception. The invalid_argument() part of the throw line means that you are constructing a new object of type invalid_argument to throw. It is one of the standard exceptions provided by the C++ Standard Library. All Standard Library exceptions form a hierarchy, which is discussed later in this chapter. Each class in the hierarchy supports a what() method that returns a const char* string describing the exception¹. This is the string you provide in the constructor of the exception.

Let's go back to the readIntegerFile() function. The most likely problem to occur is for the file open to fail. That's a perfect situation for throwing an exception. This code throws an exception of type std::exception, which requires the <exception> header. The syntax looks like this:

```
vector<int> readIntegerFile(string_view fileName)
{
    ifstream inputStream(fileName.data());
    if (!inputStream.fail()) {
        // We failed to open the file: throw an exception
        throw exception();
    }

    // Read the integers one-by-one and add them to a vector
    vector<int> integers;
    int temp;
    while (inputStream >> temp) {
        integers.push_back(temp);
    }

    return integers;
}
```