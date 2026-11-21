```
cok = accumulate( colors.begin(), colors.end(),
ColorMatch( 0, &combo, &guess ),
ColorMatch::Count );
```

We'll look at the ColorMatch helper in a moment.

Phase 2 is to calculate pok, the number of pegs with the right color and
position. To do this, we're going to use what may seem like an inappropriate
algorithm:

```
pok = inner_product( comb.begin(), comb.end(),
guess.begin(), 0,
plus<int>(),
equal_to<char>() ),
```

We're not performing mathematical matrix calculations here, so why use
inner_product()? The short answer is, because it's there.

The longer answer is that it's the algorithm whose behavior is the closest to what's wanted.
The inner_product() algorithm:

+   - Takes two input ranges
+   - Performs a specified operation (let's call it op2) on the two first elements of the
+   ranges, then on the two second elements of the ranges, and so on; and
+   - Performs another specified operator (let's call it op1) to combine the results.

It happens that the defaults for op1 and op2, respectively, are addition and multipli-
cation. But what we want is only slightly different. For op1, addition is fine, and we
just want op2 to return 1 if the two characters are equal, and 0 otherwise, which hap-
pens to be what you get when you use equality comparison à la equal_to<char>() and
let the resulting bool promote to an int.

If the name inner_product() still worries you, think of this standard algorithm as
a kind of mélange of accumulate(), which counts things in a single input range, and
transform, which processes two input ranges, with a dash of flexibility to customize
what to do with the elements from the two ranges. A mathematical inner product
calculation is a special case of the same description, but the inner_product() algo-
rithm is specified more generally and can adapt to different ways of combining and
tallying input sequences, as we've just seen.

```
cout << cok << '<' << pok,
(pok == comb.size())
? cout << "~ solved!\n", true
: (Prompt(), false);
}
```

Finally, the operator also generates the user interface, including guess feedback
and the subsequent prompt or completion message.

When it comes to nonstatic data members, we need only the obvious one: