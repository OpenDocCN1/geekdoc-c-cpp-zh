Figure 5-5 showed annotations with examples of the primary entity types. Table 5-4 shows the example in a tabular form.

# Table 5-4: An Example of a Name

| Party Name | Party Name Type | Party Name Component Type | Legal Party Name Component Type Value | Party Name Component |
|---|---|---|---|---|
| Mr. David Charles Hay II | Birth name | Title | Mr. | Mr. |
| | | | Mrs. | |
| | | | Ms. | |
| | | | Dr. | |
| | | | Professor | |
| | | Given name | (no list of values) | David |
| | | Middle name | (no list of values) | Charles |
| | | Surname | (no list of values) | Hay |
| | | Suffix | II | II |
| | | | III | |
| | | | IV | |
| | | | Esq. | |

# Business Rule

If a Party Name Role Type is constrained to one or more Legal Name Component Values, then any instance of Party Name Component that is an example of that Party Name Component Type must have as its Component Name the “value” of one of those Legal Name Component Values.

Translation: If a Party Name Component Type is constrained to one or more Party Legal Name Component Value, any Party Name Component must be an example of one of those values.