```
fnfnexamp.m
function fnfnexamp (funh)
% fnfnexamp receives the handle of a function
% and plots that function of x (which is 1:25:6)
% Format: fnfnexamp(function handle)
x = 1 : 25 : 6 ;
y = funh (x) ;
plot (x, y, 'ko')
xlabel ( 'x' )
ylabel ( 'fn(x)' )
title (Func2str (funh) )
end
```

What we want to do is pass a function to be the value of the input argument funh, such as sin, cos, or tan. Simply passing the name of the function does not work:

```
>> fnfnexamp(sin)
??? Error using ==> sin
Not enough input arguments.
```

Instead, we have to pass the handle of the function:

```
>> fnfnexamp(@sin)
```

which creates the y vector as sin(x) and then brings up the plot as seen in Figure 10.1. The function func2str converts a function handle to a string; this is used for the title.

![](bbox=[0.35, 0.6, 0.85, 0.9])

FIGURE 10.1 Plot of sin created by passing handle of function to plot