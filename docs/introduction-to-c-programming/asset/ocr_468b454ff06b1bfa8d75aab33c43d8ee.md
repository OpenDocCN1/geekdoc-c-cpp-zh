```
exampleHeader(5) ;

displaySumSmallest(5) ;
displaySumSmallest(3) ;
displaySumSmallest(8) ;

return 0;
} // main
```

# Returning Values from C Functions

Functions have the ability to return a single value to the calling routine. This is primarily useful when the function is designed to perform a calculation that results in a single value.

Inside the function, you specify what value you wish to return with the return command.

```
return command Syntax:

**return value;**

return command Semantics:

"The function immediately returns to the calling function when the return statement is executed."

return can appear many times in a function definition.
```

The example below shows the definition and use of two short yet powerful functions that return values.

upper() is designed to convert a single character argument to its uppercase equivalent. It only converts lowercase letters and leaves all other characters unchanged. It returns the resultant character.

larger() is designed to return the larger of the two integer values passed to it. Note that one of the examples uses the function to simplify the process of finding the largest of three and then four values.