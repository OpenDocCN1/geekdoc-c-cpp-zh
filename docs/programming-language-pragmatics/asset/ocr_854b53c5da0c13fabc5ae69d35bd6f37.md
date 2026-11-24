Note the use of both <- assignment for array elements and := assignment for references. (Keep in mind that the exclamation point indicates dereference, not logical negation.) Note also the use of semicolons to separate the assignments inside the while loop, and again to separate the while loop from the assignment to a. (!) The for and while loops both evaluate to (), as do both <- and := assignments.

# EXAMPLE 11.51
A simple exception

```
exception Not_found;
```

# EXAMPLE 11.52
An exception with arguments

In more complex cases, an exception can take arguments:

```
exception Bad_arg of float * string;
```

This latter exception might be raised by a hypothetical trigonometry library:

```
let arc_cos x =
  if x < -1. || x > 1. then raise (Bad_arg (x, "in arc_cos"))
  else acos x;;
```

The predefined acos function simply returns a "not-a-number" value (NaN— Section C-5.2.2) when its argument has a magnitude larger than 1.

# EXAMPLE 11.53
Catching an exception

Exceptions are caught in a clause with a try expression:

```
let special_meals =
  [("Tim Smith", "vegan"); ("Fatima Hussain", "halal")];;

let meal_type p =
  try find p special_meals with Not_found -> "default";;

meal_type "Tim Smith";;   ==> "vegan"
meal_type "Peng Chen";;   ==> "default"
```

An exception with an argument is only slightly more complicated:

```
open Printf;; (* formatted I/O library *)
let c = try arc_cos v with Bad_arg (arg, loc) ->
  (eprintf "Bad argument %f %a\n" arg loc; 0.0);;
```

Note that the expression after the arrow must have the same type as the expression between the try and with. Here we have printed an error message and then (after the semicolon) provided a value of 0.