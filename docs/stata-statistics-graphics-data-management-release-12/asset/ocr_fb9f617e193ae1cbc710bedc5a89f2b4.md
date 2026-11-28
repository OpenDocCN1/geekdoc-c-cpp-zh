# # Creating temporary variables

st_tempname() can return a vector of temporary variable names.

```
```
idx = st_addvar("double", st_tempname(5))
```
```

creates five temporary variables, each of type double.

# # Handling errors

There are three common reasons why st_addvar() might fail: the variable name is invalid or a variable under that name already exists or there is insufficient memory to add another variable. If there is a problem adding a variable, st_addvar() will abort with error. If you wish to avoid the traceback log and just have Stata issue an error, use st_addvar() and code

```
```
if ((idx = st_addvar("double", "nayvar"))<0) exit(error(idx))
```
```

If you are adding multiple variables, look at the first element of what _st_addvar() returns:

```
```
if ((idx = _st_addvar(types, names))[1]<0) exit(error(idx))
```
```

# # Using nofill

The three-argument versions of st_addvar() and _st_addvar() allow you to avoid filling in the values of the newly created variable. Filling in those values with missing really is a waste of time if the next thing you are going to do is fill in the values with something else. On the other hand, it is important that all the observations be filled in on the new variable before control is returned to Stata, and this includes returning to Stata because of subsequent error or the user pressing Break. Thus use of nofill != 0 is not, in general, recommended. Filling in values really does not take that long.

If you are determined to save the computer time, however, see [M-5] breakkey(). To do things right, you need to set the break key off, create your variable, fill it in, and turn break-key processing back on.

There is, however, a case in which use of nofill != 0 is acceptable and such effort is not required: when you are creating a temporary variable. Temporary variables vanish in any case, and it does not matter whether they are filled in before they vanish.

Temporary variables in fact vanish not when Mata ends but when the ado-file calling Mata ends, if there is an ado-file. We will assume there is an ado-file because that is the only case in which you would be creating a temporary variable anyway. Because they do not disappear until later, there is the possibility of there being an issue if the variable is not filled in. If we assume, however, that your Mata program is correctly written and does fill in the variable ultimately, then the chances of a problem are minimal. If the user presses Break or there is some other problem in your program that causes Mata to abort, the ado-file will be aborted, too, and the variable will vanish.

Let us add that Stata will not crash if a variable is not filled in, even if it regains control. The danger is that the user will look at the variable or, worse, use it and be baffled by what he or she sees, which might concern not only odd values but also NaNs and worse.