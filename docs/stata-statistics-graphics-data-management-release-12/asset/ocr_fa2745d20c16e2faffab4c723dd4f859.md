```
```
: x = .
: st_view(x, ., "mpg", 0)
:
: CP = crosscross(1.0 , x,1)
: mean = CP(1)/CP(2)
```
```

quadcross() returns a double-precision result just as does cross(). The difference is that quadcross() uses quad precision internally in calculating sums.

# > Example 8: Means of multiple variables

```
```
: X = .
: st_view(X, ., "mpg weight displ", 0)
:
: CP = cross(1,0 , X,1)
: n = cols(CP)
: means = CP[|1\-1|] :/ CP[n]
```
```

Comments: The above logic will work for one variable, too. With mean(), the solution would be

```
```
: X = .
: st_view(X, ., "mpg weight displ", 0)
:
: means = mean(X, 1)
```
```

# > Example 9: Weighted means of multiple variables

```
```
: M = w = X = .
: st_view(M, ., "w mpg weight displ", 0)
: st_subview(w, M, ., 1)
: st_subview(X, M, ., (2..))
:
: CP = cross(1,0, w, X,1)
: n = cols(CP)
: means = CP[|1\-1|] :/ CP[n]
```
```

Comments: Note how similar this solution is to the unweighted solution: w now appears as the middle argument of cross(). The line CP = cross(1,0, w, X,1) could also be coded CP = cross(w,0, X,1); it would make no difference.

The mean() solution to the problem is

```
```
: M = w = X = .
: st_view(M, ., "w mpg weight displ", 0)
: st_subview(w, M, ., 1)
: st_subview(X, M, ., (2..))
:
: means = mean(X, w)
```
```