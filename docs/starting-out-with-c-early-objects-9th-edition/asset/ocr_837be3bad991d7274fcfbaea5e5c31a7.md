Notice that the statements inside the body of the if construct are contained within a set of curly braces. This creates what C++ calls a block and lets the compiler know which statements are associated with the if. The opening brace must be located after the if condition and before the first statement in the body. However, while following this requirement, different programmers choose different places to locate it. The two most common placements are shown in Figure 4-3. This book uses the form shown on the left. Your instructor will tell you what form he or she wants you to use.

Program 4-2 illustrates the use of an if statement. The user enters three test scores and the program calculates their average. If the average equals 100, the program congratulates the user on earning a perfect score.

# Program 4-2

```
// This program correctly averages 3 test scores,
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   int score1, score2, score3;
   double average;

   // Get the three test scores
   cout << "Enter 3 test scores and I will average them: ";
   cin >> score1 >> score2 >> score3;

   // Calculate and display the average score
   average = (score1 + score2 + score3) / 3.0;
   cout << fixed << showpoint << setprecision(1);
   cout << "Your average is " << average << endl;

   // If the average equals 100, congratulate the user
   if (average == 100)
   {
      cout << "Congratulations! ";
      cout << "That's a perfect score!\n";
   }
   return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter 3 test scores and I will average them: 80 90 70[Enter]
Your average is 80.0

# Program Output with Other Example Input Shown in Bold

Enter 3 test scores and I will average them: 100 100 100[Enter]
Your average is 100.0
Congratulations! That's a perfect score!