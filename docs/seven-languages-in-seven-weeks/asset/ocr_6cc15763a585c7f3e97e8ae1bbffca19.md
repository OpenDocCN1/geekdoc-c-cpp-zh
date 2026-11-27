```
batate$ lein new seven-languages
Created new project in: seven-languages
batate$ cd seven-languages/
seven-languages batate$
```

Then, I can start the Clojure console, called the repl:

```
seven-languages batate$ lein repl
Copying 2 files to /Users/batate/lein/seven-languages/lib
user=>
```

...and I'm off to the races. Underneath, leiningen is installing some dependencies and calling Java with a few Clojure Java archives (jars) and options. Your installation may require you to start the repl some other way. From here on out, I'll just tell you to start the repl.

After all of that work, you have a primitive console. When I ask you to evaluate code, you can use this repl, or you can use one of any number of IDEs or editors that have Clojure support.

Let's type some code:

```
user=> (println "Give me some Clojure!")
Give me some Clojure!
nil
```

So, the console is working. In Clojure, you'll enclose any function call entirely in parentheses. The first element is the function name, and the rest are the arguments. You can nest them, too. Let's demonstrate the concept with a little math.

# Calling Basic Functions

```
user=> (- 1)
-1
user=> (+ 1 1)
2
user=> (* 10 10)
100
```

That's just basic math. Division is a little more interesting:

```
user=> (/ 1 3)
1/3
user=> (/ 2 4)
1/2
user=> (/ 2.0 4)
0.5
user=> (class (/ 1 3))
clojure.lang.Ratio
```