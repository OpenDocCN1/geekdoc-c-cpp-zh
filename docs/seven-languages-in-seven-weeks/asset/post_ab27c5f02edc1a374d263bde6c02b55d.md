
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

# Bindings

As in most of the other languages we've looked at so far, the process of assigning parameters based on the inbound arguments is called _binding_. One of the nice things about Clojure is its ability to access any portion of any argument as a parameter. For example, say you had a line, represented as a vector of points, like this:

```
user=> (def line [[0 0] [10 20]])
#'user/line
user=> line
[[0 0] [10 20]]
```

You could build a function to access the end of the line, like this:

```
user=> (defn line-end [ln] (last ln))
#'user/line-end
user=> (line-end line)
[10 20]
```

But we don't really need the whole line. It would be nicer to bind our parameter to the second element of the line. With Clojure, it's easy:

```
(defn line-end [[_ second]] second)
#'user/line-end
user=> (line-end line)
[10 20]
```

The concept is called _destructuring_. We're taking a data structure apart and grabbing only the pieces that are important to us. Let's take a closer look at the bindings. We have `[[_ second]]`. The outer brackets define the parameter vector. The inner brackets say we're going to bind to individual elements of a list or vector. `_` and `second` are individual parameters, but it's idiomatic to use `_` for parameters you want to ignore. In English, we're saying "The parameters for this function are _ for the first element of the first argument, and `second` for the second element of the first argument."

We can also nest these bindings. Let's say we have a tic-tac-toe board, and we want to return the value of the middle square. We'll represent the board as three rows of three, like this:

```
user=> (def board [[x :o :x] [:o :x :o] [:o :x :o]])
#'user/board
```

Now, we want to pick up the second element of the second row of three, like this:

```
user=> (def center [[_ [_ c _] _]] c)
#'user/center
```

Beautiful! We're essentially nesting the same concept. Let's break it down. The bindings are [[[_ c _] _]]. We'll bind one parameter to the inbound argument, [[_ _ c]]. That parameter says we're going to ignore the first and third elements, which are the top and bottom rows in our tic-tac-toe board. We'll focus on the middle row, which is [_ c _]. We're expecting another list and grabbing the center one.

```
user=> (center board)
:x
```

We can simplify that function in a couple of different ways. First, we don't have to list any of the wildcard arguments that come after the target arguments:

```
(defn center [[_ [_ c]]] c)
```

Next, destructuring can happen in the argument list or also in a let statement. In any Lisp, you'll use let to bind a variable to a value. We could use let to hide the destructuring from the clients of the center function:

```
(defn center [board]
  (let [[_ [_ c]] board] c))
```

let takes two arguments. First is a vector with the symbol you want to bind ([[_ c]]) followed by the value (board) that you want bound. Next is some expression that presumably uses that value (we just returned c). Both forms produce equivalent results. It all depends on where you want the destruction to happen. I'll show you a couple of brief examples using let, but understand that you could also use them within an argument list.

You can destructure a map:

```
user=> (def person {:name "Jabba" :profession "Gangster"})
#'user/person
user=> (let [{name :name person} person] (str "The person's name is " name))
"The person's name is Jabba"
```

You can also combine maps and vectors:

```
user=> (def villains [{:name "Godzilla" :size "big"} {:name "Ebola" :size "small"}])
#'user/villains
user=> (let [[{name :name villains}] villains] (str "Name of the second villain: " name))
"Name of the second villain: Ebola"
```

We bound to a vector, skipping the first and picking out the name of the second map. You can see the influence of Lisp on Prolog and, by extension, Erlang. Destructuring is simply a form of pattern matching.

# Anonymous Functions

In Lisp, functions are just data. Higher-order functions are built into the language from the ground up because code is just like any other kind of data. Anonymous functions let you create unnamed functions. It's a fundamental capability for every language in this book. In Clojure, you'll define a higher-order function with the `fn` function. Typically, you'll omit the name, so the form looks like `(fn [parameters]* body)`. Let's take an example.

Let's use an argument to a higher-order function to build a list of word counts, given a list of words. Let's say we have a list of people's names:

```
user=> (def people ["Lea", "Han Solo"])
#'user/people
```

We can compute the length of one word like this:

```
user=> (count "Lea")
3
```

We can build a list of the lengths of the names, like this:

```
user=> (map count people)
(3 8)
```

You've seen these concepts before. `map` in this context is a higher-order function. In Clojure, that concept is easy because a function is a list, just like any other list element. You can use the same building blocks to compute a list having twice the lengths of person names, like this:

```
user=> (defn twice-count [w] (* 2 (count w)))
#'user/twice-count
user=> (twice-count "Lando")
10
user=> (map twice-count people)
(6 16)
```

Since that function is so simple, we can write it as an anonymous function, like this:

```
user=> (map (fn [w] (* 2 (count w))) people)
(6 16)
```

We can also use a shorter form:

```
user=> (map #(* 2 (count %)) people)
(6 16)
```

With the short form, `#` defines an anonymous function, with `%` bound to each item of the sequence. `#` is called a *reader macro*.

Anonymous functions give you convenience and leverage to create a function that doesn't need a name right now. You've seen them in other languages. Here are some of the functions on collections that use higher-order functions. For all of these functions, we're going to use a common vector, called v:

```
user=> (def v [3 1 2])
#'user/v
```

We'll use that list with several anonymous functions in the following examples.

## apply

apply applies a function to an argument list. (apply f '(x y)) works like (f x y), like this:

```
user=> (apply + v)
6
user=> (apply max v)
3
```

## filter

The filter function works like find_all in Ruby. It takes a function that is a test and returns the sequence of elements that pass the test. For example, to get only the odd elements or the elements less than 3, use this:

```
user=> (filter odd? v)
(3 1)
user=> (filter #(< % 3) v)
(1 2)
```

We'll take a deeper look at some of the anonymous functions as we look deeper into Clojure sequences. For now, let's take a break and see what Rich Hickey, creator of Clojure, has to say.

# Interview with Rich Hickey, Creator of Clojure

Rich Hickey answered some questions for the readers of this book. He had a special interest in why this Lisp version could be more broadly successful than other Lisps, so this interview is a little more extensive than most. I hope you find his answers as fascinating as I did.

> **Bruce Tate:** Why did you write Clojure?
> 
> **Rich Hickey:** I'm just a practitioner who wanted a predominantly functional, extensible, dynamic language, with a solid concurrency story, for the industry-standard platforms of the JVM and CLR and didn't find one.
