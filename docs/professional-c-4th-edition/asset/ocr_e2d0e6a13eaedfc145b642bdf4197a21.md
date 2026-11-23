![](bbox=[0.14, 0.1, 0.9, 0.42])

# FIGURE 14-3

All of the exceptions thrown by the C++ Standard Library are objects of classes in this hierarchy. Each class in the hierarchy supports a `what()` method that returns a `const char*` string describing the exception. You can use this string in an error message.

Most of the exception classes (a notable exception is the base `exception` class) require you to set in the constructor the string that is returned by `what()`. That's why you have to specify a string in the constructors for `runtime_error` and `invalid_argument`. This has already been done in examples throughout this chapter. Here is another version of `readIntegerFile()` that includes the file name in the error message. Note also the use of the standard user-defined literal `"s"`, introduced in Chapter 2, to interpret a string literal as an `std::string`.

```
```cpp
vector<int> readIntegerFile(string_view fileName)
{
    ifstream inputStream{fileName.data()};
    if (inputStream.fail()) {
        // We failed to open the file: throw an exception
        const string error = "Unable to open file "s + fileName.data();
        throw invalid_argument(error);
    }

    // Read the integers one-by-one and add them to a vector
    vector<int> integers;
    int temp;
    while (inputStream >> temp) {
```
```