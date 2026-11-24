```
initialize = function() {
  objs <- .get_objects_digests() # call helper
  initFields(ws_objects = objs[[1]],
             ws_objects_digests = objs[[2]])
  callSuper()
},
refresh = function() {
  objs <- .get_objects_digests()
  cur_objects <- objs[[1]]
  cur_digests <- objs[[2]]
  ## changes?
  if(length(cur_digests) != ws_objects_digests ||
     length(ws_objects_digests) == 0 ||
     any(cur_digests != ws_objects_digests)) {
    ws_objects <<- cur_objects # signal
    ws_objects_digests <<- cur_digests
  }}

```

To simplify the work for our views, our model provides a get method that filters its return value to specified classes. This class is specified with a character string and may include a not operator.

```
WSModel$methods(
  get = function(klass) {
    "class a string, such as 'numeric' or '!function'"
    if(missing(klass) || length(klass) == 0)
      return(ws_objects)
    ## if we have klass, more work
    ind <- sapply(mget(ws_objects, .GlobalEnv),
                  function(x) {
                    any(sapply(klass, function(j) {
                      if(grepl("^!", j))
                        !is(x, substr(j, 2, nchar(j)))
                      else
                        is(x, j)
                    }))
                  })
    ##
    if(length(ind))
      ws_objects[ind]
    else
      character(0)
  })

```

Finally, our model defines a convenience method to add an observer using the naming convention of objectProperties.

```
WSModel$methods(
  add_observer = function(FUN, ...) {

```