```
(* Utility function to check for list membership *)
let rec contains l x eq =
  match l with
  | [] -> false
  | h::t -> if eq h x then true
            else contains t x eq;;
```

```
(* Utility function to remove element from list *)
let rec remove l x eq =
  match l with
  | [] -> []
  | h::t -> if eq h x then t
            else h::remove t x eq;;
```

```
(* Utility function to apply f to all elements of a list *)
let rec iter f l =
  match l with
  | [] -> ()
  | h::t -> f h;
            iter f t;;
```

```
let eqAgent a1 a2 =
  let a1s = a1.toString() in
  let a2s = a2.toString() in
  compare a1s a2s = 0;;
```

```
let eqEvent e1 e2 =
  let elc = e1.getContent() in
  let e2c = e2.getContent() in
  let e1p = e1.getPublisher() in
  let e2p = e2.getPublisher() in
  let e1s = e1.getSpace() in
  let e2s = e2.getSpace() in
  compare elc e2c = 0 &&&
  compare e1p e2p = 0 &&&
  compare e1s e2s = 0;;
```

Figure 11.13 Utility functions in JoCaml for list operations, and Agent and Event equality testing.