```
// Prevent assignment and pass-by-value
ObjectPool(const ObjectPool<T>& src) = delete;
ObjectPool<T>& operator=(const ObjectPool<T>& rhs) = delete;

// The type of smart pointer returned by acquireObject().
using Object = std::shared_ptr<T>;

// Reserves and returns an object for use.
Object acquireobject();

private:
    // Stores the objects that are not currently in use by clients.
    std::queue<std::unique_ptr<T>> mFreeList;
};
```

# # Introducing the Microsoft Visual C++ Testing Framework

Microsoft Visual C++ comes with a built-in testing framework. The advantage of using a unit testing framework is that it allows the developer to focus on writing tests instead of dealing with setting up tests, building logic around tests, and gathering results. The following discussion is written for Visual C++ 2017.

> > **NOTE** If you are not using Visual C++, there are a number of open-source unit testing frameworks available. Google Test is one such framework for C++, and the Boost Test Library is another one. They both include a number of helpful utilities for test developers, and options to control the automatic output of results.

To get started with the Visual C++ Testing Framework, you have to create a test project. The following steps explain how to test the ObjectPool class:

+   1. Start Visual C++, create a new project, select Visual C++ ➤ Test ➤ Native Unit Test Project, give the project a name, and click OK.
+   
+   2. The wizard creates a new test project, which includes a file called unittest1.cpp. Select this file in the Solution Explorer and delete it, because you will add your own files.
+   
+   3. Add empty files called ObjectPoolTest.h and ObjectPoolTest.cpp to the newly created test project.
+   
+   4. Add an #include "stdafx.h" as the first line in ObjectPoolTest.cpp. (This line is required for the precompiled header feature of Visual C++.)

Now you are ready to start adding unit tests to the code.