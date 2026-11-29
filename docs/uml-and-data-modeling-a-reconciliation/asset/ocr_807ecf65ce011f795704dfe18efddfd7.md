This is done through specifying a Party Identifier Assignment that is of a Party Identifier and to a Party Type. That is, for example, one can assert that the Party Identifier “Employer Identification Number” may only be assigned to a Party that is an example of the Party Type “Company”.

The same constraint is described by Party Name Assignment. Party Names such as “married name” and “personal name” can only be embodied in Party Names of Parties that are examples of the Party Type “Person”. (Indeed, the Party Types “male person” and “female person” can be added as Party Types that are each a sub-type of Person, even though they don’t appear as sub-types. In that case, the Party Name Type “maiden name” could be constrained to “female person”).

Table 5-5 shows some examples of Party Name Types being assigned to Party Types.

| <<ID>> of Party Name Type | <<ID>> to Party Type |
|---|---|
| Given Name | Person |
| Corporate | Company |
| Official Name | |
| Location Name | Government |

Note that in a data model, only the existence of constraints such as these assignments can be shown. Since they will ultimately be implemented via program code, rather than database structures, the constraints themselves must be specified separately. The constraints are: