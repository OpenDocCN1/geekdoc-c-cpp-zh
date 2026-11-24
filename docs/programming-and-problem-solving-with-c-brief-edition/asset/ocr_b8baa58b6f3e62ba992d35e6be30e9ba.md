```
// Zero out the array of counters
for (int counter = 0; counter < 26; counter++)
    counters[counter] = 0;
getline(inFile, line); // Read a line
while (inFile)
{
    limit = line.length();
    for (int counter = 0; counter < limit; counter++)
    // Access each character in the line
    if (isalpha(line.at(counter)))
    {
    // Increment the character's counter
    index = toupper(line.at(counter)) - 'A';
    counters[index]++;
    }
    getline(inFile, line); // Read a line
}
for (int counter = 0; counter < 26; counter++)
cout << static_cast<char>(counter + 'A') << ": "
<< counters[counter] << endl;
return 0;
}
```

Output (shown here in four columns to save space):

![](bbox=[0.21, 0.52, 0.96, 0.68])

Notice that the index has to be converted back to a character for the output. This version is the reverse of the original: The character 'A' is added to the index and the result cast back to a character.

# Passing Arrays as Arguments

In Chapter 8, we said that if a variable is passed to a function and it is not to be changed by the function, then the variable should be passed by value instead of by reference. We specifically excluded stream variables (such as those representing data files) from this rule and said that there would be one more exception. Arrays are this exception.