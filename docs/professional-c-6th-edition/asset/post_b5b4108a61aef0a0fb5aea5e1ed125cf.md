
Note that the code in this example is error prone and not recommended. A proper solution for this example's case is to make the m_data member a container, such as std::vector, or a smart pointer, such as unique_ptr, and to remove the function-try-block.

Function-try-blocks are not limited to constructors. They can be used with ordinary functions as well. However, for normal functions, there is no useful reason to use function-try-blocks because they can just as easily be converted to a simple try/catch block inside the function body. One notable difference when a function-try-block on a normal function compared to a constructor is that rethrowing the current exception or throwing a new exception in the catch statements is not required, and the C++ runtime will not automatically rethrow the exception. Using the return keyword in such catch statements is allowed.

> **WARNING** Avoid using function-try-blocks!
> 
> Function-try-blocks are usually necessary only when you have raw resources as data members. Raw resources should be avoided by using RAII classes such as std::vector or unique_ptr. The RAII design pattern is discussed in Chapter 32.

## Errors in Destructors

You should handle all error conditions that arise in destructors in the destructors themselves. You should not let any exceptions be thrown from destructors, for a couple of reasons:

- 1. What action would clients take? Clients don't call destructors explicitly; destructors are called automatically for them. If you throw an exception from a destructor, what is a client supposed to do? There is no reasonable action the client can take, so there is no reason to burden that code with exception handling.
- 2. The destructor is your one chance to free memory and resources used in the object. If you waste your chance by exiting the function early due to an exception, you will never be able to go back and free the memory or resources.
- 3. Destructors are implicitly marked as noexcept, unless they are explicitly marked with noexcept(false) or the class has any subobjects with a noexcept(false) destructor. If you throw an exception from a noexcept destructor, the C++ runtime calls std::terminate() to terminate the application.
- 4. Destructors can run during the process of stack unwinding while there is another exception being handled. If you throw an exception from the destructor in the middle of stack unwinding, the C++ runtime calls std::terminate() to terminate the application. For the brave and curious, C++ does provide the ability to determine, in a destructor, whether you are executing as a result of a normal function exit or delete call or because of stack unwinding. The function uncaught_exceptions(), declared in <exception>, returns the number of uncaught exceptions, that is, exceptions that have been thrown but that have not reached a matching catch yet. If the result of uncaught_exceptions() is greater than zero, then you are in the middle of stack unwinding. However, correct use of this function is complicated, messy, and should be avoided. Note that before C++17, the function was called uncaught_exception() (singular) and returned a bool that was true if you were in the middle of stack unwinding. This singular version is deprecated since C++17 and removed since C++20.

> WARNING Be careful not to let any exceptions escape from a destructor.

## EXCEPTION SAFETY GUARANTEES

Now that you are fluent in working with exceptions, it's time to discuss exception safety guarantees. There are several levels of guarantees you can provide for code you write so that users of your code know what can be expected when an exception is thrown. The following exception safety guarantees can be specified for a function:

- > **Nothrow (or nofail) exception guarantee**: The function never throws any exceptions.
- > **Strong exception guarantee**: If an exception is thrown, all involved objects are rolled back to the state they were in before the function was called. An example of code providing this guarantee is the copy-and-swap idiom introduced in Chapter 9.
- > **Basic exception guarantee**: If an exception is thrown, all involved objects remain in a valid state, and no resources are leaked. However, the objects could be in another state than they were before the function was called.
- > **No guarantee**: When an exception is thrown, the application can be in any invalid state, resources might be leaked, memory might be corrupted, and so on.

> NOTE If a function can throw exceptions, then it should provide, at the very least, a basic exception guarantee.

## SUMMARY

This chapter described the issues related to error handling in C++ programs and emphasized that you must design and code your programs with an error-handling plan. By reading this chapter, you learned the details of C++ exceptions syntax and behavior. You learned how to write custom exception classes that automatically embed the location where an exception was raised and the full stack trace at that moment. The chapter also covered some of the areas in which error handling plays a large role, including I/O streaming, memory allocation, constructors, and destructors. The chapter finished with the different kinds of exception safety guarantees a function can provide.

## EXERCISES

By solving the following exercises, you can practice the material discussed in this chapter. Solutions to all exercises are available with the code download on the book's website at www.wiley.com/go/proc++6e. However, if you are stuck on an exercise, first reread parts of this chapter to try to find an answer yourself before looking at the solution from the website.

### Exercise 14-1: Without compiling and executing, find and correct the errors in the following code:

```cpp
// Throws a logic_error exception if the number of elements
// in the given dataset is not even.
void verifyDataSize(const vector<int>& data)
{
    if (data.size() % 2 != 0)
        throw logic_error ("Number of data points must be even." );
}

// Throws a logic_error exception if the number of elements
// in the given dataset is not even.
// Throws a domain_error exception if one of the datapoints is negative.
void processData(const vector<int>& data)
{
    // Verify the size of the given dataset.
    try {
        verifyDataSize(data);
    } catch (const logic_error& caughtException) {
        // Write message on standard output.
        printIn(cerr, "Invalid number of data points in dataset. Aborting.");
        // And rethrow the exception.
        throw caughtException;
    }

    // Verify for negative datapoints.
    for (auto& value : data) {
        if (value < 0)
            throw domain_error ("Negative datapoints not allowed." );
    }
    // Process data ...
}

int main()
{
    try {
        vector data { 1, 2, 3, -5, 6, 9 };
        processData(data);
    } catch (const logic_error& caughtException) {
        printIn(cerr, "logic_error: {}", caughtException.what());
        printIn(cerr, "domain_error: {}", caughtException.what());
    }
}
```

Exercise 14-2: Take the code from the bidirectional I/O example from Chapter 13. You can find this in the Ch13\2_Bidirectional folder in the downloadable source code archive. The example implements a changeNumberForID() function. Retrofit the code to use exceptions on all places you deem appropriate. Once your code is using exceptions, do you see a possible change you can make to the changeNumberForID() function header?

Exercise 14-3: Add proper error handling using exceptions to your person database solution of Exercise 13-3.

Exercise 14-4: Take a look at the code in Chapter 9 for the Spreadsheet example that includes support for move semantics using swap(). You can find the entire code in the downloadable source code archive in the folder ch09_07_SpreadsheetMoveSemantics-withSwap. Add proper error handling to the code, including handling of memory allocation failures. Add a maximum width and height to the class and include the proper verification checks. Write your own exception class, InvalidCoordinate, which stores both an invalid coordinate and the range of allowed coordinates. Use it in the verifyCoordinate() member function. Write a couple of tests in main() to test various error conditions.
