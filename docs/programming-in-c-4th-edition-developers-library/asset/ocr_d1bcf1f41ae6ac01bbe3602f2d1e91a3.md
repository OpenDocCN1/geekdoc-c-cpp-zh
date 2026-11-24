```
const struct entry dictionary[100] =
    { { "aardvark", "a burrowing African mammal" },
      { "abyss", "a bottomless pit" },
      { "acumen", "mentally sharp; keen" },
      { "addle", "to become confused" },
      { "aerie", "a high nest" },
      { "affix", "to append; attach" },
      { "agar", "a jelly made from seaweed" },
      { "ahoy", "a nautical call of greeting" },
      { "aigrette", "an ornamental cluster of feathers" },
      { "ajar", "partially opened" }
    };

```

```
int entries = 10;
int entryNumber;
int lookup (const struct entry dictionary [], const char search[], const int entries);

```

```
if ( argc != 2 )
{
    fprintf (stderr, "No word typed on the command line.\n");
    return EXIT_FAILURE;
}

```

```
entryNumber = lookup (dictionary, argv[1], entries);

if ( entryNumber != -1 )
    printf ("%s\n", dictionary[entryNumber].definition);
else
    printf ("Sorry, %s is not in my dictionary.\n", argv[1]);

return EXIT_SUCCESS;
}

```

The main() routine tests to make certain that a word was typed after the program name when the program was executed. If it wasn't, or if more than one word was typed, the value of argc is not equal to 2. In this case, the program writes an error message to standard error and terminates, returning an exit status of EXIT_FAILURE.

If argc is equal to 2, the lookup function is called to find the word pointed to by argv[1] in the dictionary. If the word is found, its definition is displayed.

As another example of command-line arguments, Program 15.3 was a file-copy program. Program 16.1, which follows, takes the two filenames from the command line rather than prompting the user to type them in.