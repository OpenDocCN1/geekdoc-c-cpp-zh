```
int main()
{
   Ground object;
   return 0;
}
```

# # 15.4 Redefining Base Class Functions

**CONCEPT:** A base class member function may be redefined in a derived class.

![](bbox=[0.08, 0.29, 0.18, 0.42])

Inheritance is commonly used to extend a class or give it additional capabilities. Sometimes it may be helpful to overload a base class function with a function of the same name in the derived class. For example, recall the GradedActivity class that was presented earlier in this chapter:

```
class GradedActivity
{
   protected:
      char letter;       // To hold the letter grade
      double score;      // To hold the numeric score
      void determineGrade(); // Determines the letter grade
   public:
      // Default constructor
      GradedActivity()
         { letter = ' '; score = 0.0; }

      // Mutator function
      void setScore(double s)
         { score = s;
           determineGrade();}

      // Accessor functions
      double getScore() const
         { return score; }

      char getLetterGrade() const
         { return letter; }
};
```

This class holds a numeric score and determines a letter grade based on that score. The setScore member function stores a value in score, then calls the determineGrade member function to determine the letter grade.

Suppose a teacher wants to "curve" a numeric score before the letter grade is determined. For example, Dr. Harrison determines that in order to curve the grades in her class she must multiply each student's score by a certain percentage. This gives an adjusted score, which is used to determine the letter grade.

The following CurvedActivity class is derived from the GradedActivity class. It multiplies the numeric score by a percentage, and passes that value as an argument to the base class's setScore function. (This file is stored in the Student Source Code Folder Chapter 15\CurvedActivity.)