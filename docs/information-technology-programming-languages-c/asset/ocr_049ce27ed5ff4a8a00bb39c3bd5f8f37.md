release operation on those same locations. Informally, performing a release operation on A forces prior side effects on other memory locations to become visible to other threads that later perform a consume or an acquire operation on A. “Relaxed” atomic operations are not synchronization operations even though, like synchronization operations, they cannot contribute to data races. — end note]

4 All modifications to a particular atomic object M occur in some particular total order, called the modification order of M. [Note: There is a separate order for each atomic object. There is no requirement that these can be combined into a single total order for all objects. In general this will be impossible since different threads may observe modifications to different objects in inconsistent orders. — end note]

5 A release sequence headed by a release operation A on an atomic object M is a maximal contiguous sub-sequence of side effects in the modification order of M, where the first operation is A, and every subsequent operation

+   (5.1) — is performed by the same thread that performed A, or

+   (5.2) — is an atomic read-modify-write operation.

6 Certain library calls synchronize with other library calls performed by another thread. For example, an atomic store-release synchronizes with a load-acquire that takes its value from the store (32.4). [ Note: Except in the specified cases, reading a later value does not necessarily ensure visibility as described below. Such a requirement would sometimes interfere with efficient implementation. — end note ] [Note: The specifications of the synchronization operations define when one reads the value written by another. For atomic objects, the definition is clear. All operations on a given mutex occur in a single total order. Each mutex acquisition “reads the value written” by the last mutex release. — end note]

7 An evaluation A carries a dependency to an evaluation B if

+   (7.1) — the value of A is used as an operand of B, unless:

+   (7.1.1) — B is an invocation of any specialization of std::kill_dependency (32.4), or

+   (7.1.2) — A is the left operand of a built-in logical AND (&&, see 8.14) or logical OR (||, see 8.15) operator, or

+   (7.1.3) — A is the left operand of a conditional (?, see 8.16) operator, or

+   (7.1.4) — A is the left operand of the built-in comma (,) operator (8.19);

+   or

+   (7.2) — A writes a scalar object or bit-field M, B reads the value written by A from M, and A is sequenced before B, or

+   (7.3) — for some evaluation X, A carries a dependency to X, and X carries a dependency to B.

> [Note: “Carries a dependency to” is a subset of “is sequenced before”, and is similarly strictly intra-thread. — end note]

8 An evaluation A is dependency-ordered before an evaluation B if

+   (8.1) — A performs a release operation on an atomic object M, and, in another thread, B performs a consume operation on M and reads a value written by any side effect in the release sequence headed by A, or

+   (8.2) — for some evaluation X, A is dependency-ordered before X and X carries a dependency to B.

> [Note: The relation “is dependency-ordered before” is analogous to “synchronizes with”, but uses release/consume in place of release/acquire. — end note]

9 An evaluation A inter-thread happens before an evaluation B if

+   (9.1) — A synchronizes with B, or

+   (9.2) — A is dependency-ordered before B, or