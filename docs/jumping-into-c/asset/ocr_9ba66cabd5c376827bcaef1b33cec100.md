# Chapter 13 quiz solution

1. Which of the following is the proper declaration of a pointer?
A. int x;
B. int &x;
C. ptr x;
D. int *x;

2. Which of the following gives the memory address of integer variable a?
A. *a;
B. a;
C. &a;
D. address ( a );

3. Which of the following gives the memory address of a variable pointed to by pointer p_a?
A. p_a;
B. *p_a;
C. &p_a;
D. address ( p_a );

4. Which of the following gives the value stored at the address pointed to by the pointer p_a?
A. p_a;
B. val ( p_a );
C. *p_a;
D. &p_a;

5. Which of the following properly declares a reference?
A. int *p_int;
B. int &my_ref;
C. int &my_ref = &my_orig_val;
D. int &my_ref = my_orig_val;

6. Which of the following is not a good time to use a reference?
A. To store an address that was dynamically allocated from the free store
B. To avoid copying a large value when passing it into a function
C. To force that a parameter to a function is never NULL
D. To allow a function to access the original variable passed to it, without using pointers