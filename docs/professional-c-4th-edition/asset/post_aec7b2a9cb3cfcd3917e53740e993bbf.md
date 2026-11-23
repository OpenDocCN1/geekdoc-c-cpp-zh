
```
// Prevent assignment and pass-by-value
ObjectPool(const ObjectPool<T>& src) = delete;
ObjectPool<T>& operator=(const ObjectPool<T>& rhs) = delete;

// The type of smart pointer returned by acquireObject().
using Object = std::shared_ptr<T>;

// Reserves and returns an object for use.
Object acquireObject();

private:
    // Stores the objects that are not currently in use by clients.
    std::queue<std::unique_ptr<T>> mFreeList;
};
```

## Introducing the Microsoft Visual C++ Testing Framework

Microsoft Visual C++ comes with a built-in testing framework. The advantage of using a unit testing framework is that it allows the developer to focus on writing tests instead of dealing with setting up tests, building logic around tests, and gathering results. The following discussion is written for Visual C++ 2017.

> **NOTE** If you are not using Visual C++, there are a number of open-source unit testing frameworks available. Google Test is one such framework for C++, and the Boost Test Library is another one. They both include a number of helpful utilities for test developers, and options to control the automatic output of results.

To get started with the Visual C++ Testing Framework, you have to create a test project. The following steps explain how to test the ObjectPool class:

- 1. Start Visual C++, create a new project, select Visual C++ ➤ Test ➤ Native Unit Test Project, give the project a name, and click OK.
- 2. The wizard creates a new test project, which includes a file called unittest1.cpp. Select this file in the Solution Explorer and delete it, because you will add your own files.
- 3. Add empty files called ObjectPoolTest.h and ObjectPoolTest.cpp to the newly created test project.
- 4. Add an #include "stdafx.h" as the first line in ObjectPoolTest.cpp. (This line is required for the precompiled header feature of Visual C++.)

Now you are ready to start adding unit tests to the code.

The most common way is to divide your unit tests into logical groups of tests, called *test classes*. You will now create a test class called `ObjectPoolTest`. The basic code in `ObjectPoolTest.h` for getting started is as follows:

```
#pragma once
#include <CppUnitTest.h>

TEST_CLASS(ObjectPoolTest)
{
public:
};
```

This code defines a test class called `ObjectPoolTest`, but the syntax is a bit different compared to standard C++. This is so that the framework can automatically discover all the tests.

If you need to perform any tasks that need to happen prior to running the tests defined in a test class, or to perform any cleanup after the tests have been executed, then you can implement an initialize method and a cleanup method. Here is an example:

```
TEST_CLASS(ObjectPoolTest)
{
public:
    TEST_CLASS_INITIALIZE(setUp);
    TEST_CLASS_CLEANUP(tearDown);
};
```

Because the tests for `ObjectPool` are relatively simple and isolated, empty definitions will suffice for `setUp()` and `tearDown()`, or you can simply remove them altogether. If you do need them, the beginning stage of the `ObjectPoolTest.cpp` source file is as follows:

```
#include "stdafx.h"

#include "ObjectPoolTest.h"

void ObjectPoolTest::setUp() { }
void ObjectPoolTest::tearDown() { }
```

That's all the initial code you need to start developing unit tests.

> NOTE In real-world scenarios, you usually divide the testing code and the code you want to test into separate projects. In the interest of keeping this example succinct, I have not done this here.

## Writing the First Test

Because this may be your first exposure to the Visual C++ Testing Framework, or to unit tests at large, the first test will be a very simple one. It tests whether 0 < 1.

An individual unit test is just a method of a test class. To create a simple test, add its declaration to the `ObjectPoolTest.h` file:

```
TEST_CLASS(ObjectPoolTest)
{
public:
    TEST_CLASS_INITIALIZE(setUp);
    TEST_CLASS_CLEANUP(tearDown);

    TEST_METHOD(testSimple); // Your first test!
};
```

The implementation of this test uses Assert::IsTrue(), defined in the Microsoft::VisualStudio::CppUnitTestFramework namespace, to perform the actual test. In this case, the test claims that 0 is less than 1. Here is the updated ObjectPoolTest.cpp file:

```
#include "stdafx.h"
#include "ObjectPoolTest.h"

using namespace Microsoft::VisualStudio::CppUnitTestFramework;

void ObjectPoolTest::setUp() { }

void ObjectPoolTest::tearDown() { }

void ObjectPoolTest::testSimple()
{
    Assert::IsTrue(0 < 1);
}
```

That's it. Of course, most of your unit tests will do something a bit more interesting than a simple assert. As you will see, the common pattern is to perform some sort of calculation, and then assert that the result is the value you expect. With the Visual C++ Testing Framework, you don't even need to worry about exceptions; the framework catches and reports them as necessary.

## Building and Running Tests

Build your solution by clicking Build ➤ Build Solution, and open the Test Explorer (Test ➤ Windows ➤ Test Explorer), shown in Figure 26-4.

After having built the solution, the Test Explorer automatically displays all discovered unit tests. In this case, it displays the testSimple unit test. You can run the tests by clicking the “Run All” link in the upper-left corner of the window. When you do that, the Test Explorer shows whether the unit tests succeed or fail. In this case, the single unit test succeeds, as shown in Figure 26-5.

If you modify the code to assert that 1 < 0, the test fails, and the Test Explorer reports the failure, as shown in Figure 26-6.

![](img/824a9160aaa61f71870f6e44ff1591b0_948_0.png)

![](img/824a9160aaa61f71870f6e44ff1591b0_949_0.png)

![](img/824a9160aaa61f71870f6e44ff1591b0_949_1.png)

The lower part of the Test Explorer window displays useful information related to the selected unit test. In case of a failed unit test, it tells you exactly what failed. In this case, it says that an assertion failed. There is also a stack trace that was captured at the time the failure occurred. You can click the hyperlinks in that stack trace to jump directly to the offending line—very useful for debugging.

## Negative Tests

You can write negative tests, tests that do something that should fail. For example, you can write a negative test to test that a certain method throws an expected exception. The Visual C++ Testing Framework provides the Assert::ExpectException() function to handle expected exceptions. For example, the following unit test uses ExpectException() to execute a lambda expression that throws an std::invalid_argument exception. The template type parameter for ExpectException() specifies the type of exception to expect.

```
void ObjectPoolTest::testException()
{
    Assert::ExpectException<std::invalid_argument>(
        []{ throw std::invalid_argument("Error"); },
        L"Unknown exception caught.");
}
```

## Adding the Real Tests

Now that the framework is all set up and a simple test is working, it’s time to turn your attention to the ObjectPool class and write some code that actually tests it. All of the following tests will be added to ObjectPoolTest.h and ObjectPoolTest.cpp, just like the earlier initial test.

First, copy the ObjectPool.h header file next to the ObjectPoolTest.h file you created, and then add it to the project.

Before you can write the tests, you'll need a helper class to use with the ObjectPool class. The ObjectPool creates objects of a certain type and hands them out to the caller as requested. Some of the tests will need to check if a retrieved object is the same as a previously retrieved object. One way to do this is to create a pool of serial objects—objects that have a monotonically increasing serial number. The following code shows the Serial.h header file defining such a class:

```cpp
#include <cstddef> // For size_t

class Serial
{
public:
    Serial();
    size_t getSerialNumber() const;

private:
    static size_t sNextSerial;
    size_t mSerialNumber;
};
```

And here are the implementations in Serial.cpp:

```cpp
#include "stdafx.h"
#include "Serial.h"

size_t Serial::sNextSerial = 0; // The first serial number is 0.

Serial::Serial()
    : mSerialNumber(sNextSerial++) // A new object gets the next serial number.
{
}

size_t Serial::getSerialNumber() const
{
    return mSerialNumber;
}
```

Now, on to the tests! As an initial sanity check, you might want a test that creates an object pool. If any exceptions are thrown during creation, the Visual C++ Testing Framework will report an error:

```cpp
void ObjectPoolTest::testCreation()
{
    ObjectPool<Serial> myPool;
}
```

Don't forget to add a TEST_METHOD(testCreation); statement to the header file. This holds for all subsequent tests as well. You also need to add an include for "ObjectPool.h" and for "Serial.h" to the ObjectPoolTest.cpp source file.
