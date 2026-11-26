copy constructor would invoke itself if it accepted the copy source by value, which would result in an endless copy loop.

Q. Are class and struct similar?
A. In principle, yes, they are similar—with minor differences. When you don't specify the access qualifier (private or public) of a member, class assumes them to be private by default, whereas struct assumes them to be public. The same is true for public and private inheritance.

# Workshop

The Workshop provides quiz questions to help you solidify your understanding of the material covered and exercises to provide you with experience in using what you've learned. Try to answer the quiz and exercise questions before checking the answers in Appendix E and be certain you understand the answers before continuing to the next lesson.

# Quiz

+   1. When you create an instance of a class using new, where is the class created?
+   2. A class has a raw pointer int* that contains a dynamically allocated array of integers. Does sizeof() report different sizes, depending on the number of integers in the dynamic array?
+   3. All your class members are private, and your class does not contain any declared friend class or function. Who can access these members?
+   4. Can one class member method invoke another?
+   5. What is a constructor good for?
+   6. What is a destructor good for?

# Exercises

+   1. BUG BUSTERS: What is wrong in the following class declaration?
+   Class Human
+   {
+    int age;
+    string name;
+    public:
+    Human() {}
+    }
+   2. How would the user of the class in Exercise 1 access the member Human::age?
+   3. Write a better version of the class in Exercise 1 that initializes all parameters using an initialization list in the constructor.
+   4. Write a Circle class that computes the area and circumference, given a radius that is