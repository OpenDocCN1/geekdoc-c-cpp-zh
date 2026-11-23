day2 = "Tuesday";
day = day1 + day2;

Results in the concatenated string of:

"MondayTuesday"

Note that a space is not automatically added between the strings. If you wanted a space between the two days, then a space must be added explicitly:

day1 + " " + day2

# DISPLAY 2.5 The string Class

```
1 #include <iostream>
2 #include <string>
3 using namespace std;
4 int main()
5 {
6 string middle_name, pet_name;
7 string alter_ego_name;
8 
9 cout << "Enter your middle name and the name of your pet.\n";
10 cin >> middle_name;
11 cin >> pet_name;
12 
13 alter_ego_name = pet_name + " " + middle_name;
14 
15 cout << "The name of your alter ego is ";
16 cout << alter_ego_name << "." << endl;
17 
18 return 0;
19 }
20 }
```

# Sample Dialogue 1

Enter your middle name and the name of your pet.
Parker Pippen
The name of your alter ego is Pippen Parker.

# Sample Dialogue 2

Enter your middle name and the name of your pet.
Parker
Mr. Bojangles
The name of your alter ego is Mr. Parker.