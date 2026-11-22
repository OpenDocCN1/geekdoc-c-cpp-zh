As shown, there are three calls to function `reverse_input_words`, each with a different parameter value. The function returns always occur in the reverse order of the function calls—that is, we return from the last call first, then we return from the next to last call, and so on. After we return from a particular execution of the function, we display the string that was stored in `word` just prior to that function call.

stack a data structure in which the last data item added is the first data item processed

# Parameter and Local Variable Stacks

You may be wondering how C keeps track of the values of `n` and `word` at any given point. C uses the **stack** data structure that we implemented with an array in Section 9.5 (see Fig. 9.14). In this data structure, we add data items (the **push** operation) and remove them (the **pop** operation) from the same end of the list, so the last item stored is the first processed.

When executing a call to `reverse_input_words`, the system pushes the parameter value associated with the call on top of the parameter stack, and pushes a new undefined cell on top of the stack maintained for the local variable `word`. A return from `reverse_input_words` pops each stack, removing the top value.

As an example, let’s look at the two stacks as they appear right after the first call to `reverse_input_words`. One cell is on each stack, as shown.

![](bbox=[0.43, 0.56, 0.73, 0.65])

The word “bits” is stored in `word` just before the second call to `reverse_input_words`.

![](bbox=[0.43, 0.74, 0.73, 0.82])

After the second call to `reverse_input_words`, the number 2 is pushed on the stack for `n`, and the top of the stack for `word` becomes undefined again, as shown next. The value in color is at the top of each stack.