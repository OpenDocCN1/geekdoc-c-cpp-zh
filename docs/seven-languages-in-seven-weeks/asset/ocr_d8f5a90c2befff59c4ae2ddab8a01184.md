```
user=> (defn force-it [] (str "Use the force, " "Luke."))
#'user/force-it
```

The simplest form is (defn [params] body). We defined a function called force-it with no parameters. The function simply concatenated two strings together. Call the function like any other:

```
user=> (force-it)
"Use the force, Luke."
```

If you want, you can specify an extra string describing the function:

```
user=> (defn force-it
  "The first function a young Jedi needs"
  []
  (str "Use the force, " "Luke."))
```

Then, you can recall documentation for the function with doc:

```
user=> (doc force-it)
-------------------------
user/force-it
([])
"The first function a young Jedi needs"
nil
```

Let's add a parameter:

```
user=> (defn force-it
  "The first function a young Jedi needs"
  [jedi]
  (str "Use the force," jedi))
#'user/force-it
user=> (force-it "Luke")
"Use the force, Luke"
```

By the way, you can use this doc feature on any other function that specifies a documentation line:

```
user=> (doc str)
-------------------------
clojure.core/str
([] [x] [x & ys])
With no args, returns the empty string. With one arg x, returns
x.toString(). (str nil) returns the empty string. With more than
one arg, returns the concatenation of the str values of the args.
nil
```

Now that you can define a basic function, let's move on to the parameter list.