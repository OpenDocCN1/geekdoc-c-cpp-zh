```
const int entries);

printf("Enter word: ");
scanf("%14s", word);
entry = lookup(dictionary, word, entries);

if ( entry != -1 )
    printf("%s\n", dictionary[entry].definition);
else
    printf("Sorry, the word %s is not in my
dictionary.\n", word);

return 0;
}
```

# Program 9.9 Output

Click here to view code image

```
Enter word: agar
a jelly made from seaweed
```

# Program 9.9 Output (Rerun)

Click here to view code image

```
Enter word: accede
Sorry, the word accede is not in my dictionary.
```

The lookup() function sequences through each entry in the dictionary. For each such entry, the function calls the equalStrings() function to determine if the character string search matches the word member of the particular dictionary entry. If it does match, the function returns the value of the variable i, which is the entry number of the word that was found in the dictionary. The function is exited immediately upon execution of the return statement, despite the fact that the function is in the middle of executing a for loop.

If the lookup() function exhausts all the entries in the dictionary without finding a match, the return statement after the for loop is executed to return the “not found” indication (–1) back to the caller.

# A Better Search Method

The method used by the lookup() function to search for a particular word in the dictionary is straightforward enough; the function simply performs a sequential search through all the entries in the dictionary until either a match is