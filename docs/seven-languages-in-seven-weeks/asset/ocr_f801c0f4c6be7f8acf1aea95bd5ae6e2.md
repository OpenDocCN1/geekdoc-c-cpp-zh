language on the JVM. Scala. We'll rewrite the Compass program in Clojure. Let's get started.

First, we'll define a protocol. A Clojure protocol is like a contract. Types of this protocol will support a specific set of functions, fields, and arguments. Here's a protocol describing a Compass:

```
Download clojure/compass.clj

(defprotocol Compass
  (direction [c])
  (left [c])
  (right [c]))
```

This protocol defines an abstraction called Compass and enumerates the functions that a Compass must support—direction, left, and right with the specified number of arguments. We are now free to implement the protocol with defrecord. Next, we'll need the four directions:

```
(def directions [:north :east :south :west])
```

We'll need a function to handle a turn. Recall that our base direction is an integer, 0, 1, 2, and 3 represent :north, :east, :south, and :west, respectively. Every 1 you add to the base will move the compass ninety degrees to the right. We'll take the remainder of the base/4 (more precisely, base/number-of-directions) so that we'll wrap around correctly from :west to :north, like this:

```
(defn turn
  [base amount]
  (rem (+ base amount) (count directions)))
```

The turn works, just as you'd expect. I'll load the compass file and then use the turn functions:

```
user=> (turn 1 1)
2
user=> (turn 3 1)
0
user=> (turn 2 3)
1
```

That is, turning right once from :east gives :south, turning right once from :west gives :north, and turning right three times from :south gives :east.

It's time to implement the protocol. We do that with defrecord. We'll do that in pieces. First, we use defrecord to declare we're implementing the protocol, like this:

```
(defrecord SimpleCompass [bearing]
  Compass
```