**Bruce Tate:** What do you like about it the most?

**Rich Hickey:** I like the emphasis on abstractions in the data structures and library and the simplicity. Maybe that's two things, but they are related.

**Bruce Tate:** What feature would you change if you could start over again?

**Rich Hickey:** I'd explore a different approach to numbers. Boxed numbers are certainly a sore spot on the JVM. This is an area I am actively working on.

**Bruce Tate:** What's the most interesting problem you've seen solved with Clojure?

**Rich Hickey:** I think Flightcaster^4 (a service that predicts flight delays in real time) leverages many aspects of Clojure—from using the syntactic abstraction of macros to make a DSL for the machine learning and statistical inference bits to the Java interop for working with infrastructure like Hadoop and Cascading.

**Bruce Tate:** But how can Clojure be more broadly successful when so many other dialects of Lisp have failed?

**Rich Hickey:** This is an important question! I'm not sure I would characterize the major dialects of Lisp (Scheme and Common Lisp) as having failed at their missions. Scheme was an attempt at a very small language that captured the essentials of computation, while Common Lisp strove to standardize the many variant dialects of Lisp being used in research. They have failed to catch on as practical tools for general-purpose production programming by developers in industry, something that neither was designed to be.

Clojure, on the other hand, is designed to be a practical tool for general-purpose production programming by developers in industry and as such adds these additional objectives to the Lisps of old. We work better in teams, we play well with other languages, and we solve some traditional Lisp problems.

**Bruce Tate:** How does Clojure work better in a team setting?

**Rich Hickey:** There is a sense in which some Lisps are all about maximally empowering the individual developer, but Clojure recognizes that development is a team effort. For example, it doesn't support user-defined reader macros, which could lead to code being written in small incompatible micro-dialects.

**Bruce Tate:** Why did you choose to run on existing virtual machines?

**Rich Hickey:** The existence of large and valuable code bases written in other languages is a fact of life today and wasn't when the older Lisps were invented. The ability to call and be called by other languages is critical, especially on the JVM and CLR.

The whole idea of standard multilanguage platforms abstracting away the host OS barely existed when the older Lisps were invented. The industry is orders of magnitude larger now, and de facto standards have arisen. Technically, the