```
int main()
{
   const int LENGTH = 30; // Size of the arrays
   char first[LENGTH]; // To hold the user's input
   char second[LENGTH]; // To hold the copy

   // Get a string from the user and store in first.
   cout << "Enter a string with no more than "
        << (LENGTH - 1) << " characters:\n";
   cin.getline(first, LENGTH);

   // Copy the contents of first to second.
   stringCopy(first, second);

   // Display the copy.
   cout << "The string you entered is:\n" << second << endl;
   return 0;
}

/********************************************************************
 * Definition of the stringCopy function. *
 * This function copies the C-string in string1 to string2. *
 ********************************************************************/
void stringCopy(char string1[], char string2[])
{
   int index = 0; // Loop counter

   // Step through string1, copying each element to
   // string2. Stop when the null character is encountered.
   while (string1[index] != '\0')
   {
      string2[index] = string1[index];
      index++;
   }

   // Place a null character in string2.
   string2[index] = '\0';
}
```

# Program Output with Example Input Shown in Bold

Enter a string with no more than 29 characters:
Thank goodness it's Friday! [Enter]
The string you entered is:
Thank goodness it's Friday!

Notice the function stringCopy does not accept an argument indicating the size of the arrays. It simply copies the characters from string1 into string2 until it encounters a null terminator in string1. When the null terminator is found, the loop has reached the end of the C-string. The last statement in the function assigns a null terminator (the '\0' character) to the end of string2, so it is properly terminated.