# 10.4 NESTED FUNCTIONS

Just as loops can be nested, meaning one inside of another, functions can be nested. The terminology for *nested functions* is that an *outer function* can have within it *inner functions*. When functions are nested, every function must have an end statement (much like loops). The general format of a nested function is as follows:

```
outer function header
    body of outer function
        inner function header
        body of inner function
    end % inner function
    more body of outer function
end % outer function
```

The inner function can be in any part of the body of the outer function so there may be parts of the body of the outer function before and after the inner function. There can be multiple inner functions.

The scope of any variable is the workspace of the outermost function in which it is defined and used. That means that a variable defined in the outer function could be used in an inner function (without passing it). A variable defined in the inner function *could* be used in the outer function, but if it is not used in the outer function the scope is just the inner function.

For example, the following function calculates and returns the volume of a cube. Three arguments are passed to it, the length and width of the base of the cube, and also the height. The outer function calls a nested function that calculates and returns the area of the base of the cube.

```
nestedvolume.m
function outvol = nestedvolume(len, wid, ht)
% nestedvolume receives the length, width, and
% height of a cube and returns the volume; it calls
% a nested function that returns the area of the base
% format: nestedvolume(length,width,height)

outvol = base * ht;

    function outbase = base
    % returns the area of the base
    outbase = len * wid;
    end % function base
end % nestedvolume function
```

> **Note**
> 
> It is not necessary to pass the length and width to the inner function, as the scope of these variables includes the inner function.