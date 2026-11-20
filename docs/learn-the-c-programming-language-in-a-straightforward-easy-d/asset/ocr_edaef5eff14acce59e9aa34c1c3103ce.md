```
if (found != std::string::npos)
{
    std::cout << "Substring found at position: " << found;
}
else
{
    std::cout << "The substring is not found.";
}
}
```

# CHAPTER 13 INTRODUCTION TO STRINGS

Here we have the main string and a substring we want to find. We supply the substring to the .find() function as an argument. We store the function's return value to a variable found. Then we check the value of this variable. If the value is not equal to std::string::npos, the substring was found. We print the message and the position of a character in the main string, where our substring was found