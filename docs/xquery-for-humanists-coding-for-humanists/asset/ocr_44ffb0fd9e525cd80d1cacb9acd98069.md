```
let $check-dates :=
function($name as xs:string?, $century as function(*)
as xs:boolean {
let $dates := local:get-dates($name)
return $century($dates)
}
```

```
let $Writers :=
(
"Shakespeare (1564-1616)",
"Milton (1608-1674)",
"Dryden (1631-1700)",
"Blake (1757-1827)",
"Keats (1795-1821)"
)
```

```
return fn:filter($writers, $check-dates?, local:is-
seventeenth#1)
```

Now is the time to explain the strange operators in the return clause above. Remember that $check-date is a variable containing a function that requires two arguments: the first must be a string (or perhaps the empty sequence) and the second has to be a function. When we write the fn:filter() expression, we know just the function that we intend to use: local:is-seventeenth(). So we can pass this function in as the second argument to $check-date.

But how do we pass in a function to a function? If we supply local:is-seventeenth(), it would look like we're calling that function without supplying any argument. But we don't want to call the function, at least not yet. We just want to let $check-dates know this is the function we plan to use to check whether items in the sequence that we filter belong to a particular time period. So we pass in a reference to our function. The mysterious #1 after the function name is a reference to its arity. The arity of a function is just a fancy name for indicating how many arguments it takes. As we recall from earlier chapters, a function with the same name might in some cases take different numbers of arguments. By including the