# # SUB

# ## SUBTYPING

```
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Strings.String.
From PLF Require Import Maps.
From PLF Require Import Types.
From PLF Require Import Smallstep.
```

# ## Concepts

We now turn to the study of _subtyping_, a key feature needed to support the object-oriented programming style.

# ### A Motivating Example

Suppose we are writing a program involving two record types defined as follows:

```
Person = {name:String, age:Nat}
Student = {name:String, age:Nat, gpa:Nat}
```

In the simply typed lambda-calculus with records, the term

```
(\r:Person. (r.age)+1) {name="Pat", age=21, gpa=1}
```

is not typable, since it applies a function that wants a two-field record to an argument that actually provides three fields, while the `T_App` rule demands that the domain type of the function being applied must match the type of the argument precisely.

But this is silly: we're passing the function a _better_ argument than it needs! The only thing the body of the function can possibly do with its record argument `r` is project the field `age` from it: nothing else is allowed by the type, and the presence or absence of an extra `gpa` field makes no difference at all. So, intuitively, it seems that this function should be applicable to any record value that has at least an age field.

More generally, a record with more fields is "at least as good in any context" as one with just a subset of these fields, in the sense that any value belonging to the longer record type can be used _safely_ in any context expecting the shorter record type. If the context expects something