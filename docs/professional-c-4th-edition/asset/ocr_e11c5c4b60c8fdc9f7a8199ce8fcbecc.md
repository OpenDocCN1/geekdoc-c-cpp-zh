```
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

# Building and Running Tests

Build your solution by clicking Build ➤ Build Solution, and open the Test Explorer (Test ➤ Windows ➤ Test Explorer), shown in Figure 26-4.

After having built the solution, the Test Explorer automatically displays all discovered unit tests. In this case, it displays the testSimple unit test. You can run the tests by clicking the “Run All” link in the upper-left corner of the window. When you do that, the Test Explorer shows whether the unit tests succeed or fail. In this case, the single unit test succeeds, as shown in Figure 26-5.

If you modify the code to assert that 1 < 0, the test fails, and the Test Explorer reports the failure, as shown in Figure 26-6.

![](bbox=[0.6, 0.52, 0.88, 0.79])