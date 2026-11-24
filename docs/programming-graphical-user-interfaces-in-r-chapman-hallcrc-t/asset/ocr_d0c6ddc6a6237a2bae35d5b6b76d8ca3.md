```
numVars <- get_numeric.vars(DF)
tkconfigure(x_combo, values = numVars)
if(! tclvalue(e$x) %%in%% numVars)
    tclvalue(e$x) <- " "
# bivariate
avail_factors <- get_two_level_factor(DF)
supply(list(factor_combo, var_equal_check),
    function(W) {
    val <- if(length(avail_factors)) "!" else " "
    tcl(W, "state", sprintf("%sdisabled", val))
    })
tkconfigure(factor_combo, values = avail_factors)
if(!tclvalue(e$f) %%in%% avail_factors)
    tclvalue(e$f) <- " "
}
    })
update_ui()
tkbind(data_combo, "<<ComboboxSelected>>", update_ui)
```

This function could be bound to a “refresh” button, or we could arrange to have it called in the background. Using the after command we could periodically check for new data frames, using a task callback. We can call this every time a new command is issued. As the call could potentially be costly, we call only if the available data frames have been changed. Here is one way to arrange that:

```
require(digest)
create_function <- function() {
    .DFs <- digest(ProgGUIinR:::avail_dfs())
    f <- function(...) {
    if((val <- digest(ProgGUIinR:::avail_dfs())) != .DFs) {
    .DFs <- val
    update_ui()
    }
    return(TRUE)
    }
}
```

Then to create a task callback we have:

```
id <- addTaskCallback(create_function())
```