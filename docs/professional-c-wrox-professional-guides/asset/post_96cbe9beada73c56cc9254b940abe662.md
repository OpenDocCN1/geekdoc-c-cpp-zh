
## Run the Tests

When you're done writing a test, you should run it right away before the anticipation of the results becomes too much to bear. The joy of a screen full of passing unit tests shouldn't be minimized. For most programmers, this is the easiest way to see quantitative data that declare your code useful and correct.

Even if you adopt the methodology of writing tests before writing code, you should still run the tests immediately after they are written. This way, you can prove to yourself that the tests fail initially. Once the code is in place, you have tangible data that shows that you accomplished what it was supposed to accomplish.

It's unlikely that every test you write will have the expected result the first time. In theory, if you are writing tests before writing code, all of your tests should fail. If one passes, either the code magically appeared or there is a problem with a test. If the code is done and tests still fail (some would say that if the tests fail, the code is actually *not done*), there are two possibilities. The code could be wrong or the test could be wrong.

### Unit Testing in Action

Now that you've read about unit testing in theory, it's time to actually write some tests. The following example draws on the object pool example from Chapter 24. As a brief recap, the object pool is a class that can be used to avoid excessive object creation. By keeping track of already created objects, the pool acts as a broker between code that needs a certain type of object and such objects that already exist.

The public interface for the ObjectPool class is as follows. Note that comments have been removed for brevity; consult Chapter 24 for details on the ObjectPool class:

```cpp
template <typename T>
class ObjectPool
{
public:
    ObjectPool(size_t chunkSize = kDefaultChunkSize)
        throw(std::invalid_argument, std::bad_alloc);
    shared_ptr<T> acquireObject();
    void releaseObject(shared_ptr<T> obj);
    // [Private/Protected methods and data omitted.]
};
```

Code snippet from ObjectPoolTest/ObjectPool.h

If the notion of an object pool is new to you, you may wish to peruse Chapter 24 before continuing with this example.

### Introducing cppunit

cppunit is an open-source unit testing framework for C++ that is based on a Java package called junit. The framework is fairly lightweight (in a good way), and it is very easy to get started. The advantage of using a framework such as cppunit is that it allows the developer to focus on writing tests instead of dealing with setting up tests, building logic around tests, and gathering results. Cppunit includes a number of helpful utilities for test developers, and automatic output in various formats. The full breadth of features is not covered here. We suggest you read up on cppunit at http://cppunit.sourceforge.net.

The most common way of using cppunit is to subclass the CppUnit::TestFixture class (note that CppUnit is the namespace and TestFixture is the class). A fixture is a logical group of tests. A TestFixture subclass can override the setUp() method to perform any tasks that need to happen prior to the tests running, as well as the tearDown() method, which can be used to clean up after the tests have run. A fixture also can maintain state with member variables. A skeleton implementation of ObjectPoolTest, a class for testing the ObjectPool class, is shown here:

```cpp
#include <cppunit/TestFixture.h>
class ObjectPoolTest : public CppUnit::TestFixture
{
public:
    void setUp();
    void tearDown();
};
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_946_0.png)

Code snippet from ObjectPoolTest/ObjectPoolTest.h

Because the tests for ObjectPool are relatively simple and isolated, empty definitions will suffice for setUp() and tearDown(). The beginning stage of the source file is shown here:

```cpp
#include "ObjectPoolTest.h"
void ObjectPoolTest::setUp() { }
void ObjectPoolTest::tearDown() { }
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_946_1.png)

Code snippet from ObjectPoolTest/ObjectPoolTest.cpp

That's all the initial code we need to start developing unit tests.

### Writing the First Test

Since this may be your first exposure to cppunit, or to unit tests at large, the first test will be a very simple one. It tests whether 0 < 1.

An individual unit test in cppunit is just a method of the fixture class. To create a simple test, add its declaration to the ObjectPoolTest.h file:

```cpp
#include <cppunit/TestFixture.h>
class ObjectPoolTest : public CppUnit::TestFixture
{
public:
    void setUp();
    void tearDown();
    void testSimple(); // Our first test!
};
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_946_2.png)

Code snippet from ObjectPoolTest/ObjectPoolTest.h

The test definition uses the CPPUNIT_ASSERT macro to perform the actual test. CPPUNIT_ASSERT, like other assert macros you may have used, surrounds an expression that *should* be true. Chapter 27 explains asserts in more detail. In this case, the test claims that 0 is less than 1, so it surrounds the statement `0 < 1` in a CPPUNIT_ASSERT macro call. This macro is defined in the `<cppunit/TestAssert.h>` file:

```cpp
#include "ObjectPoolTest.h"
#include <cppunit/TestAssert.h>

void ObjectPoolTest::setUp() { }
void ObjectPoolTest::tearDown() { }

void ObjectPoolTest::testSimple()
{
    CPPUNIT_ASSERT( 0 < 1 );
}
```

That's it. Of course, most of your unit tests will do something a bit more interesting than a simple assert. As you will see, the common pattern is to perform some sort of calculation and assert that the result is the value you expected. With cppunit, you don't even need to worry about exceptions — the framework will catch and report them as necessary.

### Building a Suite of Tests

There are a few more steps before the simple test can be run. cppunit runs a group of tests as a *suite*. A suite tells cppunit which tests to run, as opposed to a fixture, which groups tests together logically. The common pattern is to give your fixture class a static method that builds a suite containing all of its tests. In the updated versions of ObjectPoolTest.h and ObjectPoolTest.cpp, the suite() method is used for this purpose:

```cpp
#include <cppunit/TestFixture.h>
#include <cppunit/TestSuite.h>
#include <cppunit/Test.h>

class ObjectPoolTest : public CppUnit::TestFixture
{
public:
    void setUp();
    void tearDown();
    void testSimple(); // Our first test!

    static CppUnit::Test* suite();
};
```

```cpp
#include "ObjectPoolTest.h"
#include <cppunit/TestAssert.h>
#include <cppunit/TestCaller.h>

void ObjectPoolTest::setUp() { }
void ObjectPoolTest::tearDown() { }

void ObjectPoolTest::testSimple()
{
    CPPUNIT_ASSERT( 0 < 1 );
}

CppUnit::Test* ObjectPoolTest::suite()
{
    CppUnit::TestSuite* suiteOfTests =
        new CppUnit::TestSuite( "ObjectPoolTest" );
    suiteOfTests->addTest( new CppUnit::TestCaller<ObjectPoolTest>(
        "testSimple",
        &ObjectPoolTest::testSimple ) );
    return suiteOfTests; // Note that Test is a superclass of TestSuite
}
```

Code snippet from ObjectPoolTest/ObjectPoolTest.cpp

The template syntax for creating a `TestCaller` is a bit dense, but just about every single test you write will follow this exact pattern, so you can ignore the implementation of `TestSuite` and `TestCaller` for the most part.

To actually run the suite of tests and see the results, you will need a _test runner_. `cppunit` is a flexible framework. It contains several different runners that operate in different environments, such as the MFC Runner, which is designed to run within a program written with the Microsoft Foundation Classes. For a text-based environment, you should use the Text Runner, which is defined in the `CppUnit::Test::Text` namespace.

The code to run the suite of tests defined by the `ObjectPoolTest` fixture follows. It creates a runner, adds the tests returned by the `suite()` method, and calls `run()`.

```cpp
#include "ObjectPoolTest.h"
#include <cppunit/ui/text/TestRunner.h>
int main()
{
    CppUnit::TextUi::TestRunner runner;
    runner.addTest( ObjectPoolTest::suite() );
    runner.run();
    return 0;
}
```

Code snippet from ObjectPoolTest/ObjectPoolTest.cpp

To compile and run these unit tests, you will need to download, build, and install `cppunit`. Please consult the `cppunit` documentation on their website for installation instructions specific to your platform. After `cppunit` is installed, the code can be built. For example, on Linux, this can be done as follows:

```
> export LD_LIBRARY_PATH=/usr/local/lib
> g++ -I/usr/local/include/cppunit -L/usr/local/lib -lcppunit \
    -lld -std=C++0x *.cpp
```

See Bonus Chapter 2 on the website (www.wrox.com) for more information on the `-std=c++0x` flag.
