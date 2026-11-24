![](bbox=[0.283, 0.083, 0.683, 0.283])

Figure 4.10: GUI to explore return value of a model fit by the party package.

For this example, the trees are all binary trees with 0 or 2 offspring, so this data frame has only 0 or 2 rows.

```
offspring <- function(key, offspring_data) {
    if(missing(key) || length(key) == 0) # which party node?
        node <- 1
    else
        node <- as.numeric(key[length(key)]) # key is a vector

    if(nodes(gt, node)[[1]]$terminal) # return if terminal
        return(data.frame(node = node, hasOffspring = FALSE,
            description = "terminal",
            stringsAsFactors = FALSE))

    DF <- data.frame(node = integer(2), hasOffspring=logical(2),
        description = character(2),
        stringsAsFactors = FALSE)

    ## party internals
    children <- c("left","right")
    ineq <- c("< ", " > ")
    varName <- nodes(gt, node)[[1]]$split$variableName
    splitPoint <- nodes(gt, node)[[1]]$split$splitpoint

    for(i in 1:2) {
        DF[i,1] <- nodes(gt, node)[[1]][[children[i]]][[1]]
        DF[i,2] <- nodes(gt, DF[i,1])[[1]]$terminal
        DF[i,3] <- paste(varName, splitPoint, sep = ineq[i])
    }
    DF # returns a data frame
}
```

We make a simple GUI to show the widget (Figure 4.10).