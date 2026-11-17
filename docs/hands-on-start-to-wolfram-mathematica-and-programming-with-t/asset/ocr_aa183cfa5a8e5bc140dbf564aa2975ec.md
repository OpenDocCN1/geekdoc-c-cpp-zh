The plus icon immediately to the right of the slider bar can be clicked to open an Animation Controls menu for that controller. Animation Controls can be used to animate the model, incrementally step through different values for the parameter or assign a particular value to the parameter through the use of an input field.

You do not have to follow this multiline convention; you could put a Manipulate command on a single line, like:

```
Manipulate[Plot[Sin[f*x],{x,0,2π}],{f,1,5}]
```

To some, it reads more cleanly to have the command on one line; to others, having the components on different lines makes the code more readable. Choose the style that makes the most sense to you.

# Building Models with Multiple Controls

Manipulate can be used to construct interactive models with an arbitrary number of controllers. To control a model with multiple parameters, simply introduce the new parameters and their corresponding parameter specifications. With two parameters, the basic outline changes to the following:

```
Manipulate[
expression to manipulate,
first parameter specifications,
second parameter specifications]
```

The previous example can be expanded by introducing a new parameter, phase, along with a range of values for the minimum and maximum of this new parameter. Mathematica will automatically create separate controllers for each parameter and label them accordingly.