```
.self$ws_objectsChanged$connect(FUN, ...)
```

To use this model, we create a base view class, adding a new method to set the model. A view has at least two methods, an update method to refresh the view and one to set the model, so that it can play the part of an observer.

```
WSView <- setRefClass("WSView",
    methods = list(
        update = function(model) {
            "Subclass this"
        },
        set_model = function(model) {
            FUN <- function() .self$update(model)
            model$add_observer(FUN)
        }
    )
)
```

The following WidgetView class uses the template method pattern, leaving subclasses to construct the widgets through the call to initialize.

```
WidgetView <-
    setRefClass("WidgetView",
        contains = "WSView",
        fields = list(
            klass = character, # which classes to show
            widget = "ANY"
        ),
        methods = list(
            initialize = function(parent, model,
                klass=character(0), ...) {
                if(!missing(model)) set_model(model)
                if(!missing(parent)) init_widget(parent, ...)
                initFields(klass=klass)
                update(model)
                callSuper()
            },
            init_widget = function(parent, ...) {
                "Initialize widget"
            }
        )
    )
```

We write a WidgetView subclass to view the workspace objects using a gtable widget:

```
TableView <-
    setRefClass("TableView",
        contains = "WidgetView",
        methods = list(
            init_widget = function(parent, ...) {
```