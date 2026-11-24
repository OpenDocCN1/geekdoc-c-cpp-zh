# # Redefining functions

It is important to remember that Miranda does not allow identifiers, and hence functions, to be given more than one value within a script file.²

# ## 2.3 Function parameters and results

Normally, functions translate from a single argument into a single result. However, it is often necessary to translate from more than one input argument or even to have functions that do not require any input value to produce a result. This section shows how Miranda caters for these types of function and also for functions that produce an aggregate result.

# ### 2.3.1 Functions with more than one parameter

At first sight, the notion of a function having more than one parameter seems to violate the constraint that all functions are translations from a source type to a target type (and so a function to evaluate the greater of two values would be impossible). Miranda has two ways of coping with this apparent problem—currying and tuples. The currying approach is introduced in Chapter 4, whereas the tuple approach is presented below.

Employing tuples to represent the formal parameter of functions with more than one argument is a natural consequence of the fact that a tuple will have a value drawn from an aggregate type (as discussed in Chapter 1). The formal parameter can either use a single name to represent the entire tuple or the tuple composite form to give names to each of the tuple's values.

The following example shows a simple function that checks the entire parameter and therefore uses a single formal parameter name (date) for the tuple:

```
```
ismybirthday date = (date = (1, "April", 1900))
```
```

```
```
Miranda ismybirthday ::
([num,[char],num)->bool
```
```

The system response makes explicit the fact that the formal parameter date has an aggregate type with three components.

In the next example, which embellishes an input message, it is necessary to extract the individual elements of the tuple and so the composite form is used for the function parameter; the corresponding domains are shown in Figure 2.2.

```
```
timestamp (time, message)
= message ++ " at " ++ (show time) ++ " o'clock"
```
```