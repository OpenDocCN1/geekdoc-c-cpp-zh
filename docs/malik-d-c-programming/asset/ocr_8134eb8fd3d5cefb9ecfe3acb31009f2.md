Mark the following statements as valid or invalid. If a statement is invalid, explain why. (11, 12)
a. str1 = str2;
b. if (str1 == str2)
   cout << " Both strings are of the same length." << endl;
c. if (strlen(str1) >= strlen(str2))
   str1 = str2;
d. if (strcmp(str1, str2) < 0)
   cout << "str1 is less that str2." << endl;

36. Given the declaration:
char name[8] = "Shelly";
Mark the following statements as "Yes" if they output Shelly. Otherwise, mark the statement as "No" and explain why it does not output Shelly. (11)
a. cout << name;
b. for (int j = 0; j < 6; j++)
   cout << name[j];
c. int j = 0;
   while (name[j] != '\0')
   cout << name[j++];
d. int j = 0;
   while (j < 8)
   cout << name[j++];

37. Given the declaration: (11, 12)
char str1[21];
char str2[21];
a. Write a C++ statement that stores "Sunny Day" in str1.
b. Write a C++ statement that stores the length of str1 into the int variable length.
c. Write a C++ statement that copies the value of name into str2.
d. Write C++ code that outputs str1 if str1 is less than or equal to str2, and otherwise outputs str2.

38. Assume the following declarations:
char name[21];
char yourName[21];
char studentName[31];
Mark the following statements as valid or invalid. If a statement is invalid, explain why. (11, 12, 13)
a. cin >> name;
b. cout << studentName;
c. yourName[0] = '\0';