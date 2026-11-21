
previous illustration. The nesting links for all the recursive activations of split are the same, since they all have the same nearest caller. The nesting link for the quicksort activation is null, since quicksort is not nested within another function definition.

![](img/59c71329d91531d37012d04b9ebf1704_217_0.png)

It is not hard to see how the nesting link should be maintained when there is only one simple level of nesting:

- When calling a top-level function like quicksort, set the nesting link for the called activation to null. (It will not be used.)
- When calling from a top-level function to a nested function, like quicksort's call to split, set the nesting link to the address of the caller's activation record.
- When calling from a nested function to a nested function, like split's recursive call, set the nesting link for the called activation the same as the caller's nesting link.

Then, whenever a nested function needs to make a non-local reference, it can use its nesting link to find the right activation record.

Languages that allow nested function definitions at all generally allow them to be nested arbitrarily deep. But such programs can still be handled using nesting links. For example, suppose a program text has function and variable definitions nested as in this diagram:

```
function f1
variable v1
function f2
variable v2
function f3
variable v3
```

Ordinary local references—f1 referring to v1, f2 to v2, and f3 to v3—are handled in the current activation record. References that are one nesting level away—f2 referring to v1 and f3 to v2—are handled by using the nesting link. References that are two nesting levels away—f3 to v1—are handled by using the nesting links twice. When the current activation record is for f3, its nesting link is the address of an activation record for f2, and the nesting link from there is the address of an activation record for f1, which contains the variable v1. In general, references that are n nesting levels away can be handled by working back along n nesting links.

When functions are nested more than one level deep, a more complete set of rules is needed to say how the nesting link should be set when a call is made. Suppose a function nested n levels deep calls one nested m levels deep. How should the new activation record's nesting link be initialized? It is an interesting exercise (Exercise 3, at the end of this chapter) to work out all the possibilities.

Consider what is known about the program at compile time. The compiler knows how each activation record will be laid out, so it knows the offset of each variable into its activation record. The compiler also knows the nesting depth of each function definition, so it knows how many nesting levels away each reference is from the variable. Thus we know statically how many nesting links back to travel, and we know statically where within the activation record the variable will be. But we do not know the actual addresses, the values of those nesting links, until runtime.

Although a language may officially allow nesting to be arbitrarily deep, it is not uncommon to find that language implementations impose their own restrictions on nesting depth. One almost never sees programs with function definitions nested more than three levels deep. If a compiler just gives up on programs that are nested more than, say, 10 levels deep, no customer may ever observe this defect.3

3. There are, however, many anecdotes about language-system disasters caused by the assumption that programs are written by sensible people. Of course, not all programmers are sensible, and not all are people. One must always consider the possibility that the program was written by an automatic tool, like a language translator, that has no particular preference for good style. Ten levels of nesting depth may be enough for any sensible person, but that doesn't mean the language system can safely rest there.

The solution shown, using nesting links in the activation records, is not the only solution to this problem. Another variation on this solution is to keep all the nesting links in a single static array called a *display*. A third, very different approach, called *lambda lifting*, solves the problem by passing each function all the variables it needs for non-local references as extra, hidden parameters.

By implementing nesting links, we can handle languages that allow non-local references from nested function definitions. But the chapter cannot end here. We need still another trick for languages that allow functions to be passed as parameters.

## 12.7 Functions as Parameters

Many languages allow functions to be passed as parameters to other functions. Chapter 9 showed the usefulness of this in ML. When a function `f` is passed as a parameter to a function `g`, the implementation of `f` must be passed so that `g` can call it. This part of the problem is straightforward: pass the source code for `f`, the compiled code for `f`, or whatever the implementation requires when calling a function. But it turns out that just passing the implementation of `f` is not enough—at least not for ML and languages like it. Here is a simple ML example that illustrates the problem:

```
fun addXToAll (x,theList) =
   let
      fun addX y =
         y + x;
      in
         map addX theList
   end;
```

This function takes a number `x` and a list `theList` as parameters and returns a new list that is like `theList` but with `x` added to every element. For example, evaluating `addXToAll (1, [1,2,3])` gets the list `[2,3,4]`. The function works by creating a function `addX` that knows how to add the given `x` to a number. Then it applies that function to every element of the list using `map`.

You can see that the `addX` function has a non-local reference. It uses the variable `x`, which is in the activation record of `addXToAll`. So `addX` really will need a correct nesting link when it runs. But how can it get that link? `addXToAll` calls `map` passing `addX` as a parameter. It is `map` that will eventually call `addX`. Since `map` is a top-level function and `addX` is a nested function, the previous rule for initializing the nesting link was this:

- When calling from a top-level function to a nested function, set the nesting link to the address of the caller's activation record.

But that isn't the right thing to do here. The address of the caller's activation record is the right nesting link only if the nested function is actually nested inside the caller. When you have function parameters, this simple rule no longer works. A function can call any function it received as a parameter. That callee might be nested in some function other than the caller, as addX is.

To pass a function as a parameter in ML, or in any other language that allows nested functions with non-local references, a language system must pass both the implementation and the nesting link to use when calling it. In fact, such a language system will always keep the implementation and the corresponding nesting link together. In languages like ML, function values appear in many places, not just as parameters, but as the values of expressions, the values of local variables, and the values returned from functions. In all these cases, a function value includes both the implementation and the nesting link to use with it. We will illustrate such function values as ovals that contain the two parts: the implementation (in the form of an ML fn expression) and the nesting link to use when calling that function. For example, consider our function addX. Recall from Chapter 9 that the function definition fun addX y = y + x simply defines a variable addX whose value is the function—the same as if we had written the definition as val addX = fn y => y + x. So addX is bound to a function value that has the implementation fn y => y + x, and also has a nesting link that will be used whenever that implementation needs to find the value of x. We will illustrate that function value this way:

![](img/59c71329d91531d37012d04b9ebf1704_220_0.png)

Using that representation for function values, the next illustration shows what is in memory for the addXToAll example, just before the map function is called:
