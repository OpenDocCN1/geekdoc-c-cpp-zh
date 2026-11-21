Calling the function yields the same result as the built-in factorial function, as follows:

```
>> fact(5)
ans =
120
```

```
>> factorial(5)
ans =
120
```

The recursive factorial function is a very common example of a recursive function. It is somewhat of a lame example, however, since recursion is not necessary to find a factorial. A for loop can be used just as well in programming (or, of course, the built-in function in MATLAB).

Another, better, example is of a recursive function that does not return anything, but simply prints. The following function prtwords receives a sentence, and prints the words in the sentence in reverse order. The algorithm for the prtwords function follows:

+   - Receive a sentence as an input argument.
+   - Use strtok to break the sentence into the first word and the rest of the sentence.
+   - If the rest of the sentence is not empty (i.e., if there is more to it), recursively call the prtwords function and pass to it the rest of the sentence.
+   - Print the word.

The function definition follows:

```
prtwords.m
function prtwords(sent)
% prtwords recursively prints the words in a string
% in reverse order
% Format: prtwords(string)
[word, rest] = strtok(sent);
if ~isempty(rest)
   prtwords(rest)
end
disp(word)
end
```

Here is an example of calling the function, passing the sentence “what does this do”:

```
>> prtwords('what does this do')
do
this
does
what
```