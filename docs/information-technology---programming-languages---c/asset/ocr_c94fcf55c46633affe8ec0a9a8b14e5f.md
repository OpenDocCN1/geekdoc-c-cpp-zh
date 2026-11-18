[Note: Atomic operations specifying `memory_order_relaxed` are relaxed with respect to memory ordering. Implementations must still guarantee that any given atomic access to a particular atomic object _M_ be indivisible with respect to all other atomic accesses to that object. — _end note_]

2 An atomic operation _A_ that performs a release operation on an atomic object _M_ synchronizes with an atomic operation _B_ that performs an acquire operation on _M_ and takes its value from any side effect in the release sequence headed by _A_.

3 There shall be a single total order _S_ on all `memory_order_seq_cst` operations, consistent with the “happens before” order and modification orders for all affected locations, such that each `memory_order_seq_cst` operation _B_ that loads a value from an atomic object _M_ observes one of the following values:
— the result of the last modification _A_ of _M_ that precedes _B_ in _S_, if it exists, or
— if _A_ exists, the result of some modification of _M_ in the visible sequence of side effects with respect to _B_ that is not `memory_order_seq_cst` and that does not happen before _A_, or
— if _A_ does not exist, the result of some modification of _M_ in the visible sequence of side effects with respect to _B_ that is not `memory_order_seq_cst`.

[Note: Although it is not explicitly required that _S_ include locks, it can always be extended to an order that does include lock and unlock operations, since the ordering between those is already included in the “happens before” ordering. — _end note_]

4 For an atomic operation _B_ that reads the value of an atomic object _M_, if there is a `memory_order_seq_cst` fence _X_ sequenced before _B_, then _B_ observes either the last `memory_order_seq_cst` modification of _M_ preceding _X_ in the total order _S_ or a later modification of _M_ in its modification order.

5 For atomic operations _A_ and _B_ on an atomic object _M_, where _A_ modifies _M_ and _B_ takes its value, if there is a `memory_order_seq_cst` fence _X_ such that _A_ is sequenced before _X_ and _B_ follows _X_ in _S_, then _B_ observes either the effects of _A_ or a later modification of _M_ in its modification order.

6 For atomic operations _A_ and _B_ on an atomic object _M_, where _A_ modifies _M_ and _B_ takes its value, if there are `memory_order_seq_cst` fences _X_ and _Y_ such that _A_ is sequenced before _X_, _Y_ is sequenced before _B_, and _X_ precedes _Y_ in _S_, then _B_ observes either the effects of _A_ or a later modification of _M_ in its modification order.

7 For atomic operations _A_ and _B_ on an atomic object _M_, if there are `memory_order_seq_cst` fences _X_ and _Y_ such that _A_ is sequenced before _X_, _Y_ is sequenced before _B_, and _X_ precedes _Y_ in _S_, then _B_ occurs later than _A_ in the modification order of _M_.

8 [Note: `memory_order_seq_cst` ensures sequential consistency only for a program that is free of data races and uses exclusively `memory_order_seq_cst` operations. Any use of weaker ordering will invalidate this guarantee unless extreme care is used. In particular, `memory_order_seq_cst` fences ensure a total order only for the fences themselves. Fences can, in general, be used to restore sequential consistency for atomic operations with weaker ordering specifications. — _end note_]

9 An atomic store shall only store a value that has been computed from constants and program input values by a finite sequence of program evaluations, such that each evaluation observes the values of variables as computed by the last prior assignment in the sequence. The ordering of evaluations in this sequence shall be such that:
— if an evaluation _B_ observes a value computed by _A_ in a different thread, then _B_ does not happen before _A_, and
— if an evaluation _A_ is included in the sequence, then every evaluation that assigns to the same variable and happens before _A_ is included.