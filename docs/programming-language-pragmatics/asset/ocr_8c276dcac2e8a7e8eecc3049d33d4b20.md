```
open List; (* includes rev, find, and sem functions *)

type state = int;;
type 'a dfa = {
    current_state : state;
    transition_function : (state * 'a * state) list;
    final_states : state list;
};;
type decision = Accept | Reject;;

let move (d:'a dfa) (x:'a) : 'a dfa =
    { current_state = (
        let rec ... q) =
            d.transition_function in
    transition_function = d.transition_function;
    final_states = d.final_states;
};;

let simulate (d:'a dfa) (input:'a list) : (state list * decision) =
    let rec helper moves d2 remaining_input : (state option * state list) =
        match remaining_input with
        | [] -> (Some d2.current_state, moves)
        | hd :: tl ->
            let new_moves = d2.current_state :: moves in
            let helper_new_moves (move hd2 tl) in
            match ...
        | (None, moves) -> (rev moves, Reject)
        | (Some last_state, moves) ->
            ( rev last_state :: moves),
            if mem last_state d.final_states then Accept else Reject);;
```

Figure 11.3 OCaml program to simulate the actions of a DFA. Given a machine description and an input symbol i, function move searches for a transition labeled i from the start state to some new state. If the search fails, find raises exception Not_found, which propagates out of move; otherwise move returns a new machine with the same transition function and final states, but with s as its "start" state. Note that the code is polymorphic in the type of the input symbols. The main function, simulate, encapsulates a tail-recursive helper function that accumulates an inverted list of moves, returning when it has consumed all input symbols. The encapsulating function then checks to see if the helper ended in a final state; it returns the (properly ordered) series of moves, together with an Accept or Reject indication. The built-in option constructor (Example 7.6) is used to distinguish between a real state (Some s) and an error state (None).