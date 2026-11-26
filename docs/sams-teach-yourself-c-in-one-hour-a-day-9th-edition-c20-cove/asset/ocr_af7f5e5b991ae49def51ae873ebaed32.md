```
1: #include <iomanip>
2: using namespace std;
3:
4: int main()
5: {
6:   cout << "Hey - default!" << endl;
7:
8:   cout << setw(35); // set field width to 25 columns
9:   cout << "Hey - right aligned!" << endl;
10:
11:   cout << setw(35) << setfill('*');
12:   cout << "Hey - right aligned!" << endl;
13:
14:   cout << "Hey - back to default!" << endl;
15:
16:   return 0;
17: }
```

# Output

Hey - default!             Hey - right aligned!
**************Hey - right aligned!
Hey - back to default!

# Analysis

The output demonstrates the effect of setw(35) supplied to cout in Line 8 and setfill('*') supplied together with setw(35) in Line 11. You see that the latter results in the free space preceding the text being displayed with asterisks, as specified in setfill().

# Using std::cin for Input

std::cin is versatile and enables you to read input into the plain old data types, such as int, double, and char*, and you can also read lines or characters from the screen by using methods such as getline().

# Using std::cin for Input into a Plain Old Data Type

You can feed integers, doubles, and chars directly from the standard input via cin. Listing 27.4 demonstrates the use of cin in reading simple data types from the user.

# Input

Listing 27.4 Using cin to Read Input into an int, a Floating-Point Number Using Scientific Notation into a double, and Three Letters into a char