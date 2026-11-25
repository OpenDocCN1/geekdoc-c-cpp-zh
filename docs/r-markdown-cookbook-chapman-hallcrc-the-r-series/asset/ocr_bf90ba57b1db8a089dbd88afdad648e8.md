```
'''{r}
my_width <- 7
'' {r, fig.width=my_width}
plot(cars)
```

Below is an example of using an if-else statement in a chunk option:

```
'''{r}
fig_small <- FALSE # change to TRUE for larger figures
width_small <- .4
'''
width_large <- 8
'''{r, fig.width=if (fig_small) width_small else width_large}
plot(cars)
'''
```

And we have one more example below in which we evaluate (i.e., execute) a code chunk only if a required package is available:

```
'''{r, eval=require('leaflet')}
library(leaflet)
leaflet() %>% addTiles()
'''
```

In case you do not know it, require('package') returns TRUE ifthe package is available (and FALSE if not).

# 11.2 Do not stop on error

Sometimes you may want to show errors on purpose (e.g., in an R tutorial). By default, errors in the code chunks of an Rmd document will halt R. If you want to show the errors without stopping R, you may use the chunk option error = TRUE, e.g.,

```
'''{r, error=TRUE}
```