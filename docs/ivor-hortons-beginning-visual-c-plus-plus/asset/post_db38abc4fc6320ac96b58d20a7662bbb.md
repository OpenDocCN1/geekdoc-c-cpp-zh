
```cpp
{
    double zReal(0.0), cReal(0.0);
    double zImaginary(imaginaryMax - y*local*imaginaryScale);
    double cImaginary(zImaginary);
    for(int x = 0; x < imageWidth; ++x) // Iterate over pixels in a row
    {
        zReal = cReal = realMin + x*realScale;
        // Set current pixel color based on n
        SetPixel(memDC, x, 0, Color::iteratePoint(zReal, zImaginary,
            cReal, cImaginary));
    }
}

Concurrency::task_group taskGroup;
for(int y = 1; y < imageHeight; y += 2) // Iterate over image rows
{
    taskGroup.run([&](rowCalc memDC1, int y1){
        rowCalc(memDC2, y);
        taskCalc.wait();
        BitBlt(hdc, 0, y-1, imageWidth, 1, memDC1, 0, 0, SRCCOPY);
        BitBlt(hdc, 0, y, imageWidth, 1, memDC2, 0, 0, SRCCOPY);
    });
    // If there's an odd number of rows, take care of the last one
    if(imageHeight%2 == 1)
    {
        rowCalc(memDC1, imageHeight-1);
        BitBlt(hdc, 0, imageHeight-1, imageWidth, 1, memDC1, 0, 0, SRCCOPY);
    }
}

SelectObject(memDC1, oldBmp1);
SelectObject(memDC2, oldBmp2);
DeleteObject(bmp1); // Delete bitmap 1
DeleteObject(bmp2); // Delete bitmap 2
DeleteDC(memDC1); // and our working DC 1
DeleteDC(memDC2); // and our working DC 2
ReleaseDC(hWnd, hdc); // Release client area DC
}
```

This will produce the same output as the earlier version of the program.

## How It Works

The changes from the parallel_invoke version of the function are shown in bold. Only four lines are different. After creating a task_group object outside the loop, you pass a lambda expression to the run() function to execute it on another thread. The lambda expression that is the argument calls a rowCalc function object, which is defined by another lambda expression. The rowCalc function object computes the pixels for a single row in the client area of the window using the memory DC and y value that are passed as arguments. It is necessary to wrap rowCalc with another lambda expression because the argument to the run() function must be a function object that does not require arguments when it executes.

After the call to the run() function for the taskGroup object, you execute the rowCalc function object for the next row of pixels for the image. This executes concurrently with the computation initiated by the run() function for taskGroup. Calling wait() for the taskGroup object suspends execution of the current thread until the task executed by the taskGroup object is completed. You are then able to transfer the pixels from the memory DCs to the client area DC. Thus, the loop indexed by y computes two rows of the output image, concurrently, on each iteration.

## SUMMARY

In this chapter, you have learned the basic elements provided by the Parallel Patterns Library for programming to use multiple processors in an application. The PPL is effective only if you have a substantial compute-intensive task that will run on a machine with multiple processors, but such tasks can crop up quite often. Many engineering and scientific applications come into this category, as do many image-processing operations, and you can find large-scale commercial data-processing tasks that may benefit from using the PPL.

## EXERCISES

- 1. Define a function that will calculate the factorial of an integer of type long long using the parallel_for algorithm. (The factorial of an integer n is the product of all the integers from 1 to n) Demonstrate that the function works with a suitable main() function.

- 2. Define a function that will compute the sum of squares of the elements of an array<double> container as a parallel computation using the parallel_invoke algorithm. The array<double> should be passed as an argument to the function. Demonstrate that the function works with a suitable main() function, first with a limited number of known values, then with a large number of random values.

- 3. Repeat the previous exercise, but this time use a task_group object to perform the computation in parallel.

## WHAT YOU LEARNED IN THIS CHAPTER

| TOPIC | CONCEPT |
| :--- | :--- |
| The parallel_for algorithm | The parallel_for algorithm provides the equivalent of a for loop with iterations executing in parallel. You specify the task that is to be executed on each iteration by a function object or a lambda expression. |
| The parallel_for_each algorithm | The parallel_for_each algorithm provides a parallel loop that processes the contents of an STL container using iterators. |
| The parallel_invoke algorithm | You use the parallel_invoke algorithm to execute 2 to 10 tasks in parallel. You specify a task by a function object or a lambda expression. |
| The combinable class | You can use a combinable class object to manage resources that are accessed by tasks executing concurrently. |
| The task_group class | You can use a task_group object to execute one or more tasks in a separate thread of execution. A task_group object is thread-safe and can be used to initiate tasks from different threads. |
| The structured_task_group class | You can use a structured_task_group object to execute one or more tasks in separate threads of execution. A structured_task_group object is not thread-safe, and all tasks must be initiated from the same thread. Each task must be identified using a task_handle object. |
| High-resolution timers | You can use the ::QueryPerformanceFrequency() and ::QueryPerformanceCounter() functions provided by the Windows API to implement a high-resolution timer capability in an application. |

## 14

## Windows Programming with the Microsoft Foundation Classes

## WHAT YOU WILL LEARN IN THIS CHAPTER:

- The basic elements of an MFC-based program
- How Single Document Interface (SDI) applications and Multiple Document Interface (MDI) applications differ
- How to use the MFC Application Wizard to generate SDI and MDI programs
- Files generated by the MFC Application Wizard and their contents
- How an MFC Application Wizard-generated program is structured
- The key classes in an MFC Application Wizard-generated program, and how they are interconnected
- The general approach to customizing an MFC Application Wizard-generated program

In this chapter, you start down the road of serious Windows application development using the MFC. You'll get an appreciation of what code the Application wizard generates for a Microsoft Foundation Class (MFC) program and what options you have for the features to be included in your code.

You'll be expanding the programs that you generate in this chapter by adding features and code incrementally in subsequent chapters. You will eventually end up with a sizable, working Windows program that incorporates almost all the basic user interface programming techniques you will have learned along the way.

## THE DOCUMENT/VIEW CONCEPT IN MFC

When you write applications using MFC, it implies acceptance of a specific structure for your program, with application data being stored and processed in a particular way. This may sound restrictive, but it really isn’t for the most part, and the benefits in speed and ease of implementation you gain far outweigh any conceivable disadvantages. The structure of an MFC program incorporates two application-oriented entities — a document and a view — so let’s look at what they are and how they’re used.

### What Is a Document?

A document is the name given to the collection of data in your application with which the user interacts. Although the word *document* seems to imply something of a textual nature, a document isn’t limited to text. It could be the data for a game, a geometric model, a text file, a collection of data on the distribution of orange trees in California, or, indeed, anything you want. The term *document* is just a convenient label for the application data in your program, treated as a unit.

You won’t be surprised to hear that a document in your program is defined as an object of a document class. Your document class is derived from the `CDocument` class in the MFC library, and you’ll add your own data members to store items that your application requires, and member functions to support processing of that data. Your application is not limited to a single document type; you can define multiple document classes when there are several different kinds of documents involved in your application.

Handling application data in this way enables standard mechanisms to be provided within MFC for managing a collection of application data as a unit and for storing and retrieving data contained in document objects to and from disk. These mechanisms are inherited by your document class from the base class defined in the MFC library, so you get a broad range of functionality built into your application automatically, without having to write any code.

### Document Interfaces

You have a choice as to whether your program deals with just one document at a time, or with several. The **Single Document Interface**, abbreviated as **SDI**, is supported by the MFC library for programs that require only one document to be open at a time. A program using this interface is referred to as an SDI application.

For programs needing several documents to be open at one time, you can use the **Multiple Document Interface**, which is usually referred to as **MDI**. With the MDI, as well as being able to open multiple documents of one type, your program can also be organized to handle documents of different types simultaneously with each document displayed in its own window. Of course, you need to supply the code to deal with processing whatever different kinds of documents you intend to support. With an MDI application, each document is displayed in a child window of the application window. You have an additional application variant called the **multiple top-level document** architecture where each document window is a child of the desktop.
