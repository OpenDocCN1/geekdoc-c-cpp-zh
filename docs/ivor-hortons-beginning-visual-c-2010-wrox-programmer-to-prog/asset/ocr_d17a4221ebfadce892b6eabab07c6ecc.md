```
}
cs.lock(); // Lock for writing to hdc
// Transfer pixel row to client area context
BitBlt(hdc, 0, y, imageWidth, 1, memDC, 0, 0, SRCCOPY);
cs.unlock(); // Release the lock
SelectObject(memDC, oldBmp); // Delete bitmap
DeleteObject(mem); // and our working DC
});
ReleaseDC(hWnd, hdc); // Release the client DC
}
```

When you substitute this function for the function of the same name in the previous example, you are ready to go. Executing the version that uses the parallel_for algorithm, you'll be able to see the non-sequential nature of the operation, with various rows in the image being displayed at different times. On my computer, it seemed to be slightly faster than the version using the parallel_invoke algorithm.

# THE COMBINABLE CLASS TEMPLATE

The combinable class template is designed to help you with shared resources that can be segmented into thread-local variables and combined after the computation is complete. It offers advantages over using a mutex, like a critical_section object, in that you don't have to lock the shared resources and cause threads to wait. The way it works is that a combinable object can create duplicates of a shared resource, one for each thread that is to be executed in parallel. Each thread uses its own independent copy of the original shared resource. The only prerequisite is that you must be able to specify an operation that will combine the duplicates to form a single resource, once the parallel operation is complete. A very simple example of where combinable can help is a variable that is shared in a loop to accumulate a total. Consider the following fragment:

```
std::array<double, 100> values;
double sum(0.0);
for(size_t i = 0 ; i<values.size() ; ++i)
{
    values[i] = (i+1)*(i+1);
}
std::cout << "Total = " << sum << std::endl;
```

You cannot make this loop parallel without doing something about sum because it is accessed and updated on each iteration. Allowing concurrent threads to do this is likely to corrupt the value of the result. Here's how the combinable class can help you execute the loop in parallel:

```
Concurrency::combinable<double> sums;
Concurrency::parallel_for(static_cast<size_t>(0) , values.size() ,
```