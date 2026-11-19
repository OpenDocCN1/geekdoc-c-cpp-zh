+   1.19 What type casting mechanism should be used if you want to change pointer type for pointing to a different type object in an inheritance hierarchy?
+   [ ] static_cast   [ ] const_cast   [ ] dynamic_cast   [ ] reinterpret_cast

+   1.20 What features are supported in C++? Select all that apply.
+   [ ] virtual function   [ ] function overloading   [ ] operator overloading   [ ] virtual operator

+   1.21 What type of values can a throw-statement throw (return)?
+   [ ] Primitive type   [ ] String type   [ ] Object types   [ ] All of them.

+   1.22 What is a generic type?
+   [ ] A type that can take different type of values at the same time.
+   [ ] A type that contains all other types.
+   [ ] The type can be determined at run time.

+   1.23 Can a multithreading program take longer time than a single thread program that solves the same problem?
+   [ ] Yes   [ ] No

+   1.24 Why do we need the spin synchronization at the end of a MapReduce process?
+   [ ] To improve the performance of multithreading.
+   [ ] To make sure that all the threads complete their tasks.
+   [ ] To instantiate a concrete type to a generic type.

+   1.25 “Map and Reduce” is a concept for
+   [ ] defining generic type.   [ ] defining generic class.
+   [ ] defining parallel computing process.   [ ] saving memory usage.

# 2. Given the C++ code below, answer the following questions.

```
class Queue {
private:
    int queue_size;
protected:
    int *buffer; int front; int rear;
public:
    Queue(int n) {
        front = 0; rear = 0; queue_size = n;
        buffer = new int[queue_size];
    }
    virtual ~Queue(void) {delete buffer; buffer = NULL;}
    void enqueue(int v) {
        if (rear < queue_size) buffer[rear++] = v;
    }
    int dequeue(void) ( // return and remove the 1st element
```