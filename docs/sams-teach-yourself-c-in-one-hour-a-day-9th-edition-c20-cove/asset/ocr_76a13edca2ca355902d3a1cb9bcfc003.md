# # Workshop

The Workshop provides quiz questions to help you solidify your understanding of the material covered and exercises to provide you with experience in using what you've learned. Try to answer the quiz and exercise questions before checking the answers in Appendix E and be certain you understand the answers before continuing to the next lesson.

# ## Quiz

+   1. You are modeling shapes—a circle and a triangle—and want every shape to compulsorily implement the functions `Area()` and `Print()`. How would you do it?
+   2. Does every class get its own virtual function table?
+   3. My class `Fish` has two public methods, one pure virtual function, and some member attributes. Is it still an abstract base class?

# ## Exercises

+   1. Demonstrate an inheritance hierarchy that implements `Circle` and `Triangle` classes for QUIZ QUESTION 1.

+   2. BUG BUSTERS: What is the problem in the following code?
+   
+   ```cpp
+   class Vehicle
+   {
+   public:
+   	Vehicle() {}
+   	~Vehicle() {}
+   };
+   
+   class Car: public Vehicle
+   {
+   public:
+   	Car() {}
+   	~Car() {}
+   };
+   ```

+   3. In the (uncorrected) code in Exercise 2, what is the order of execution for constructors and destructors if an instance of `car` is created and destroyed like this:
+   
+   ```cpp
+   Vehicle* myRacer = new Car;
+   delete myRacer;
+   ```