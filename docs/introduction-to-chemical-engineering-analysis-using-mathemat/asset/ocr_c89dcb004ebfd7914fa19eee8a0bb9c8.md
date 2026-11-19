Perhaps, we wanted the values of x^2 for every other whole number between 0 and 20? We can get these too:

```
Table[ x^2, {x, 0, 20, 2} ]
```

```
{0, 4, 16, 36, 64, 100, 144, 196, 256, 324, 400}
```

Should we need all the values for every integer value and the mid point between them, we would specify this:

```
Table[ x^2, {x, 0, 20, .5} ]
```

```
{0., 0.25, 1., 2.25, 4., 6.25, 9., 12.25, 16., 20.25, 25., 30.25, 36., 42.25, 49., 56.25, 64.,
72.25, 81., 90.25, 100., 110.25, 121., 132.25, 144., 156.25, 169., 182.25, 196.,
210.25, 225., 240.25, 256., 272.25, 289., 306.25, 324., 342.25, 361., 380.25, 400.}
```

Notice that the output in each case is a list that is to say a group of numbers within the left and right curly brackets, { and }, with comma separations. It is important to note that most outputs are in the form of lists, even if they have only one element. Let's redo the last computation, and call the output list "ls1."

```
ls1 = Table[ x^2, {x, 0, 20, .5} ]
```

```
{0., 0.25, 1., 2.25, 4., 6.25, 9., 12.25, 16., 20.25, 25., 30.25, 36., 42.25, 49., 56.25, 64.,
72.25, 81., 90.25, 100., 110.25, 121., 132.25, 144., 156.25, 169., 182.25, 196.,
210.25, 225., 240.25, 256., 272.25, 289., 306.25, 324., 342.25, 361., 380.25, 400.}
```

This variable name is now assigned to this list, until we clear it or remove it:

```
ls1
```

```
{0., 0.25, 1., 2.25, 4., 6.25, 9., 12.25, 16., 20.25, 25., 30.25, 36., 42.25, 49., 56.25, 64.,
72.25, 81., 90.25, 100., 110.25, 121., 132.25, 144., 156.25, 169., 182.25, 196., 210.25,
225., 240.25, 256., 272.25, 289., 306.25, 324., 342.25, 361., 380.25, 400.}
```

In the next line, we clear ls1 and then show that it is no longer assigned to the list of values.

```
ls1=.
```

```
ls1
```