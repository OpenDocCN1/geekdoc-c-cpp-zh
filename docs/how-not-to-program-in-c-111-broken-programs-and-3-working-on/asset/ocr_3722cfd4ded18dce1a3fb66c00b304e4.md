# Program 91: Stacked Wrong

In the following program we define an unsafe class, stack, and a safer version of it, safe_stack. Our test program creates an array of five stacks and pushes on some test data. It prints the size of the stack. But the results are not what we expect.

```
1 /**********************************************************************
2  * stack_test -- Test the use of the classes                           *
3  *     stack and safe_stack.                                           *
4  ************************************************************************/
5 #include <iostream>
6
7 // The largest stack we can use
8 // (private to class stack and safe_stack)
9 const int STACK_MAX = 100;
10
11 /**********************************************************************
12  * stack -- Class to provide a classic stack.                          *
13  *
14  * Member functions:                                                   *
15  *     push -- Push data on to the stack.                              *
16  *     pop -- Return the top item from the                             *
17  *            stack.                                                   *
18  *
19  * Warning: There are no checks to make sure                           *
20  *     that stack limits are not exceeded.                             *
21 ************************************************************************/
22 class stack {
23  protected:
24   int count; // Number of items in the stack
25   int *data; // The stack data
26  public:
27   // Initialize the stack
28   stack(void): count(0)
29   {
30    data = new int[STACK_MAX];
31   }
32   // Destructor
33   virtual ~stack(void) {
34    delete data;
35    data = NULL;
36   }
37  private:
38   // No copy constructor
39   stack(const stack &);
```