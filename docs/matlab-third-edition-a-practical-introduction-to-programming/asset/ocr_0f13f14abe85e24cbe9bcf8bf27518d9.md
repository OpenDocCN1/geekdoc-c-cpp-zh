+   - if the rest of the sentence is not empty (in other words if there is more to it), recursively call the *prtwords* function and pass to it the rest of the sentence

+   - print the word.

The function definition follows:

```
prtwords.m
function prtwords(sent)
% prtwords recursively prints the words in a string
% in reverse order
% format: prtwords(string)
[word, rest] = strtok(sent);
if ~isempty(rest)
    prtwords(rest);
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

An outline of what happens when the function is called follows:

| Trace |
| --- |
| The function receives 'what does this do' |
| It breaks it into word – 'what', rest – 'does this do' |
| Since 'rest' is not empty, calls prtwords, passing 'rest' |
| The function receives 'does this do' |
| It breaks it into word – 'does', rest – 'this do' |
| Since 'rest' is not empty, calls prtwords, passing 'rest' |
| The function receives 'this do' |
| It breaks it into word – 'this', rest – 'do' |
| Since 'rest' is not empty, calls prtwords, passing 'rest' |
| The function receives 'do' |
| It breaks it into word – 'do', rest – '' |
| 'rest' is empty so no recursive call |
| Print 'do' |
| Print 'this' |
| Print 'does' |
| Print 'what' |