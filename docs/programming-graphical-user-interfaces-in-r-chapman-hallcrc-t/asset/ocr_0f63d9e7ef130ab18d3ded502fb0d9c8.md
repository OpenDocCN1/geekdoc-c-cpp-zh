# Choice of control

A GUI comprises one or more widgets. The appropriate choice depends on a balance of considerations. For example, many widgets offer the user a selection from one or more possible choices. An appropriate choice depends on the type and size of the information being displayed, the constraints on the user input, and the space available in the layout. As an example, Table 1.3 suggests different types of widgets used for this purpose depending on the type and size of data and the number of items to select.

Figure 1.4 shows several such controls in a single dialog. A checkbox enables an intercept, a radio group selects either full factorial or a custom model, a combo box selects the “sum of squares” type, and a list box allows for multiple selection from the available variables in the data set.

For many R object types there are natural choices of widget. For example, values from a sequence map naturally to a slider or spin button; a data frame maps naturally to a table widget; or a list with similar structure can map naturally to a tree widget. However, certain R types have less common metaphors. For instance, a formula object can be fairly complex. Figure 1.4 shows an SPSS dialog for specifying terms in a model. R power users may be much faster specifying the formula through a text entry box, but beginning R users coming to grips with the command line and the concept of a formula may benefit from the assistance of a well designed GUI. One might desire an interface that balances the needs of both types of user, or the SPSS interface may be appropriate. Knowing the potential user base is important.

# Presenting options

The widgets that receive user input need to translate that input into a command that modifies the state of the application. Commands, like R functions, often have parameters, or options. For many options, there is a discrete set of possible choices, and the user needs to select one of them. Examples include selecting a data frame from a list of data frames, selecting a variable in a data frame, selecting certain cases in a data frame, selecting a logical value for a function argument, selecting a numeric value for a confidence level or selecting a string to specify an alternative hypothesis. Clearly there can be no one-size-fits-all widget to handle the selection of a value.

# Checkboxes

A checkbox specifies a value for a logical (Boolean) option. Checkboxes have labels to indicate which variable is being selected. Combining multiple checkboxes into a group allows for the selection of one or more values at a time.