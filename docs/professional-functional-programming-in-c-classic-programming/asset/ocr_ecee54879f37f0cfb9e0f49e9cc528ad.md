```
else tch ++ (calcLine ch (col+1) line maxp) ++ tch
calcLines :: Int -> Int -> String
calcLines line maxp =
let ch = (ord "A") + line in
let l = (calcLine ch 0 line maxp) ++ "\n" in
if line == maxp
then 1
else 1 ++ (calcLines (line+1) maxp) ++ 1
```

There is a very different style to the structure of the Haskell code. Different types of brackets are used to create a list comprehension. The if...then...else construct is a built-in, and the ++ operator does the job of appending lists. The type signatures of the functions are a common practice in Haskell, although they are not strictly required. One very important distinction can't readily be seen: Haskell is a strongly typed language, whereas LISP is dynamically typed. Because Haskell has extremely strong type inference, it is usually unnecessary to tell the compiler about types explicitly; they are known at compile time. There are many other invisible differences between Haskell and LISP, but that's not the focus of this book.

Finally, here's an example in the language Erlang, chosen for certain Erlang specific elements:

```
add(A, B) ->
Calc = whereis(calcservice),
Calc ! {self(), add, A, B},
receive
{Calc, Result} -> Result
end.

mult(A, B) ->
Calc = whereis(calcservice),
Calc ! {self(), mult, A, B},
receive
{Calc, Result} -> Result
end.

loop() ->
receive
{Sender, add, A, B} ->
Result = A + B,
io:format("adding: ~p~n", [Result]),
Sender ! {self(), Result},
loop();
{Sender, mult, A, B} ->
Result = A * B,
io:format("multiplying: ~p~n", [Result]),
Sender ! {self(), Result},
loop();
Other ->
io:format("I don't know how to do ~p~n", [Other]),
loop()
end.
```