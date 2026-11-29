wanted. Why?

```
int main()
{
 int shots, goals, saves;
 double save_perce;
 char cont;

 cout.unsestf{ios::fixed);
 cout unsetf{i os :showpoint) ;
 cout << "Enter the number of shots on goal:\t";
 cin >> shots;
 cout << "Enter the number of goals scored:\t";
 cin >> goals;
 cout << endl;

 saves = shots - goals;
// Hockey shows save % as decimal to three places
 save_perce = (saves / shots);
 cout << "if there were " << shots << " shots and "
 << goals << " goals, "
 << "then the goalie's save percentage was ";

 cout.setf{i os : : fixed);
 cout. setf{ios : : showpoint) ;
 cout. precision{3); 

 cout << save-perce << endl << endl;
 return 0;
}
```

# 15.5 Review Answers

+   1. (a) reétn should be reéurn. There is an extra semicolon at the end of the function header, and one missing after the return statement.
+   (b) There are no parentheses around the addition, so $s4 will be divided by 4, then added to s1 + s2 + s3, instead of adding all four variables and then dividing the sum by 4.

+   2. Remove the unused variable cont and cout.unseff lines. Because shots and goals are both integers, the program does the math as though you are looking for an int result and doesn't store the fractional parts, even though it stores the result in a double. Change shots, goals, and saves to be of type double and the program will work as intended.